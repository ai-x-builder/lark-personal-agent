# Configuration reference for the main file, plugin manifests, and safe changes

[Project overview](../README.md) · [Architecture](../ARCHITECTURE.md) · [Workflows and rules](../DESIGN.md) · [Message protocol](protocol.md) · [Data model](data-model.md)

**Initial design proposal, pending implementation.** This proposal uses one personal TOML configuration file and a read-only JSON manifest supplied by each external plugin. File formats, paths, field names, and defaults still need validation. See [Architecture](../ARCHITECTURE.md) for the technology choices, plugin startup sequence, and dispatch model.

Before enabling a configuration, you should be able to tell what LPA can read, which instances receive the data, and which actions can run automatically. For example, you can subscribe to one project group and enable task synchronization while keeping model calls, writes to Lark (Feishu), and project access disabled.

## 1. Who maintains each setting

| Location | Owner | Contents and boundaries |
|---|---|---|
| `.lpa/config.toml` under the user’s home directory | User | Accounts, plugin instances, subscriptions, policies, routes, permissions, and runtime limits. Read only this main configuration. Do not merge rules from project directories, chat attachments, or environment variables. |
| `manifest.json` in the external plugin directory | Plugin author | Plugin ID, version, role, entry point, interface compatibility, message types, capabilities, permission requirements, parameters, and state format. The core ships equivalent declarations for built-in plugins. |
| System credential store or the tool’s own login configuration | User and credential manager | The main file stores credential references only. Adapters resolve them by account and purpose. Keep secrets out of configuration snapshots, command arguments, logs, and business messages. |
| SQLite runtime database | Core | Active revision, revocations, cursors, approvals, manual project assignments for individual tasks, and session references. Configuration changes preserve these records. |

The main file and each manifest require a positive integer `schemaVersion`. The proposed initial value for each is 1. Validate them independently of one another and of the host API, message protocol, and plugin release versions. For unsupported versions, unknown fields, duplicate keys, or type errors, identify the file, field location, and expected type. Show migration differences before upgrading, preserve the original file, and never rewrite it silently.

Restrict access to the personal directory to its owner. Never embed secrets in the main file or plugin manifests. Load external plugins only from local manifests the user selects. The entry point must stay inside the approved plugin directory. At dispatch, supply each instance only with the parameters and context it is authorized to receive. Keep the full configuration private.

## 2. Main configuration structure and fields

The top level contains the schema version and the sections below. Reference collection members by stable IDs. Omitted collections default to empty and match nothing. IDs are nonempty strings unique within their section. Display names are for presentation only. Account references must stay within the same platform, tenant, and user identity.

| Section | Principal fields and types | Defaults and constraints |
|---|---|---|
| `storage` | `dataDir` is an absolute directory path | Defaults to `.lpa/data` under the user’s home directory. Keep SQLite, the WAL, and runtime records on local storage outside project workspaces. |
| `accounts` | `platform` is an enum. `tenantId`, `userId`, and `credentialRef` are strings. | Required before enabling Lark. Verify the identity actually signed in to the tool. Never fall back to a bot, another tenant, or the current default account. |
| `instances` | `instanceId`, `pluginId`, and `accountId` are strings. `enabled` is a boolean. `settings` and `limits` are objects. | Disabled by default. External plugins also require a manifest path and approved release version. See Section 3 for parameters and override limits. |
| `subscriptions` | `sourceId` references an instance. `kind` is an enum. `enabled` is a boolean. | Disabled by default. Message subscriptions bind a chat ID to a direct or group chat. Direct chats can also verify the other participant’s ID. Task subscriptions bind to the user’s task source instance. |
| `policies` | Policy instance and subscription references, integer `priority`, objects for match conditions and branch decisions | Priority defaults to 0. Filter by sender, mentions of the user, or keywords. Configure replies and task creation independently. |
| `projects` | `workspace` is an absolute directory path. `consumerId` references an instance. `access` is an enum. | Registration sets a read-only ceiling by default. Project access still requires authorization. Resolve symlinks and enforce a shared write limit across overlapping workspaces. |
| `routes` | Router instance, scope, capability, target instance or project reference, parent task inheritance toggle | Inheritance is off by default. Scope may depend on chat ID, task list GUID, title conditions, account, and operation type. Instances must declare the required capability. |
| `permissions` | List of records specifying instance, operation, data scope, permitted destinations, and authorization mode | Deny by default. Distinguish prohibited operations, per-action approval, and scoped preauthorization. |
| `runtime` | Concurrency, queue capacities, intervals, timeouts, and retry counts | Instances can only tighten global limits. Counts and durations in seconds are integers. See Section 4 for proposed values. |

See [Workflows and rules](../DESIGN.md) for policy precedence, conflict handling, task eligibility, project matching order, and the division of responsibilities between the user and AI.

### 2.1 Subscriptions and runtime controls

**Subscription identity.** Switching to a different chat requires a new subscription ID and a fresh cursor. See [Subscriptions and message handling](../DESIGN.md#3-subscriptions-and-message-handling) for what users see on activation, disconnection, and recovery.

**暂停与撤权。** `runtime_controls` 独立于配置，重启和重载后继续生效。恢复任务处理时重新对账当前未完成任务。恢复旧备份另按[受限恢复流程](data-model.md#4-queries-retention-and-recovery)核对，不能从备份推定当前授权。

**恢复消息订阅。** `autoFrom` 记录允许自动创建新分支的最早来源位置，首次启用时取订阅激活边界。恢复时将下界推进到暂停区间结束位置。默认预览或选择个别消息时保留原游标以便回读，选择跳过时将游标也推进到该边界。核心将选择、下界、游标和解除暂停[原子提交](data-model.md#21-configuration-instances-and-ingestion)，提交失败则保持暂停。预览本身不更新正式游标或分支，手动重处理须另行授权。

按原消息的创建位置判断。时间型边界使用原始 `createdAt`，不使用编辑、观察或宿主接收时间。若时间精度不足以确定先后，只供预览。T2 创建自动分支时重查当前下界，覆盖已收未处理、重叠读取、迟到通知和重启。下界不阻断已知对象的[撤回、编辑和待办复核](../DESIGN.md#which-messages-lpa-reads)。

## 3. Plugin manifests, instance bindings, and overrides

### 3.1 Static manifest supplied by the plugin author

One manifest describes one release and can serve multiple instances. The core reads the manifest for preflight checks without starting the plugin. The same requirements apply to built-in plugins shipped with the core. Only external plugins require an executable entry point.

| Manifest field | Type and purpose | Registration constraints |
|---|---|---|
| `pluginId`, `name`, `role`, `version` | Stable ID, display name, role enum, release version string | Each plugin has a unique ID, such as `consumer.codex`, and exactly one role. Different implementations cannot claim the same ID. |
| `entrypoint`, `dependencies` | Relative entry point path and dependency list | The resolved entry point must remain inside the approved directory. Declare required runtimes, adapters, and compatible versions. The user specifies their installation locations. |
| `hostApiVersions`, `protocolVersions` | Supported host API and message protocol version ranges | 协商两者的共同版本，无交集则禁止启动。协商时确认扫描来源支持批次边界，动作插件支持[写入核验和回执](protocol.md#33-approvals-and-external-actions)。不支持时禁用对应能力。 |
| `accepts`, `emits` | 允许收发的业务消息类型列表 | 按角色和[消息目录](protocol.md#3-message-catalog)校验，禁止未声明的业务类型。控制帧由宿主 API 按通道角色和已协商能力限制，不能借此派发业务命令。 |
| `capabilities` | List of capabilities and input/output limits | Specify supported content, result formats, and support for resumption, inspection, and cancellation. For example, a project consumer can declare that it resumes work by session reference. |
| `requiredPermissions`, `optionalPermissions` | Operations, accounts, projects, and data scopes needed for each purpose | Declarations specify requirements only. Missing required permissions disable the instance. Missing optional permissions disable only the affected capabilities. |
| `settingsSchema` | Parameter definition object | Specify types, required fields, ranges, defaults, and allowed overrides. Credential parameters accept references only and have no default credentials. |
| `limits`, `stateVersion` | Concurrency and timeout limits, private state format version | Constrain instance settings. Check existing state for compatibility during upgrades. On incompatibility, retain the original records and flag the need for migration. |

### 3.2 User-configured instances and runtime bindings

**Instance binding.** The main file identifies each instance by `instanceId`, for example `codex-mobile`. It references one `pluginId` and one `accountId`. A plugin may have several configurations across projects, each with a unique instance ID. External instances also specify an absolute `manifestPath` and a release version in `approvedVersion`. The manifest must match the bound plugin ID and version. Set tool paths explicitly as required by the adapter manifest. Report missing fields by name. Never substitute a different account or the current working directory.

**Allowed overrides.** Instance `settings` can replace defaults only where the manifest allows overrides. Omitted parameters inherit manifest defaults. Reject activation if required values are still missing. Instance `limits` can only tighten concurrency, capacity, timeouts, or retry counts within global and plugin limits. Report out-of-range values without silently correcting them. Instances cannot change roles, interface compatibility, message types, or declared permission requirements.

**Runtime verification.** At each initialization, the core binds the account, instance, and generation to the actual channel. Capabilities reported during the handshake can only narrow the set already declared and authorized. Handshakes, work results, and message content cannot instruct the core to change configuration. Changes to a running instance require an explicit reload as described in Section 5.

### 3.3 Permissions and data destinations

**Permissions.** Intersect user grants, plugin declarations, instance restrictions, and the chat or project scope, then check current revocations. Rules can only recommend actions. Authorize model access to data, sending replies, creating tasks, project writes, and marking tasks complete in Lark separately. Permission to send an approved template automatically does not cover AI-generated text. Pause a branch if a required policy or approval channel is unavailable.

**Data destinations.** Before enabling a model, specify its instance, purpose, permitted input fields, and project scope. A local tool calling a remote model also requires approval for the network destination and outgoing content. A model authorized only to read task titles cannot receive raw direct messages or project files. Changing providers or expanding the data scope requires fresh authorization. Disable any capability whose access restrictions cannot be enforced.

## 4. Suggested runtime settings

Use these as starting points for integration testing and adjust them based on rate limits, queue depth, and observed durations. Durations, capacities, and concurrency limits must be positive. Retry counts may be zero. Instance settings cannot override the core’s serialization guarantees.

| Setting | Proposed default | Behavior at the limit |
|---|---|---|
| Message polling interval, overlap window, task scan interval | 15 seconds, 30 seconds, 300 seconds | 同一订阅不能并发扫描。回读不早于首次激活，重叠读取须去重，并遵守[恢复后的自动处理下界](#21-subscriptions-and-runtime-controls)。 |
| Concurrency per instance, global concurrency for project runs | 1, 2 | Queue excess work. Allow only one active run per task and one writer per workspace. |
| In-memory outbound capacity per instance | 64 commands | 暂停预取，未领取的命令保留在 SQLite 中。为核验、取消、对账和结果预留独立容量。 |
| Persistent queue high and low watermarks per instance | 1,000 commands, 500 commands | At the high watermark, slow related upstream ingestion and keep processing queued commands. Resume normal ingestion at the low watermark, which must be lower than the high watermark. Never discard final results. |
| External plugin handshake, single Lark call, single run timeout | 10 seconds, 30 seconds, 1,800 seconds | A failed handshake disables the instance. Reconcile timed-out writes and runs before proceeding. Timeouts cannot release a write claim. |
| User approval validity | 86,400 seconds | Expire the request and require a fresh preview before approval. Waiting consumes no execution slot. |
| Additional retries after transient failures | 3 retries | Retry only safe reads or operations confirmed to have had no effect. Back off and respect rate limits and the original deadline. Never repeat an operation with an unknown outcome. |

## 5. Preflight checks, activation, and recovery

Read the configuration at startup or when the user explicitly reloads it. Saving a file alone triggers no external actions. Preflight checks validate structure, references, paths, and compatibility, then verify identity, dependencies, available permissions, and instance capabilities. The preview shows changes to read access, data destinations, automatic actions, affected work, and permissions. Use simulated events to explain matches without calling models, writing to Lark, or starting project work.

**Two independent identifiers.** The core applies defaults and stores a snapshot without secrets in `config_revisions`. It includes rules, bindings, permission ceilings, credential references, and plugin versions. Each snapshot has an immutable `configRevision`. Business records refer to the revision used for each decision. The instance `generation` increases with each restart. An unchanged configuration can span multiple generations. Late receipts from older generations are for reconciliation and auditing only.

| Stage | Core behavior |
|---|---|
| Preflight failure | Reject the entire candidate for structural errors, violations of account boundaries, or invalid shared references. On first startup without a valid configuration, offer diagnostics only. For an invalid plugin manifest, private setting error, or missing dependency, identify the instance, field, and affected branches. Isolate that instance on first startup and let others continue. Treat a failed replacement as an activation failure. |
| User confirms the change | Pause affected ingestion and new dispatches together. Persist revocations and tighter restrictions first, then invalidate approvals outside the new scope. Recheck permissions for batches awaiting storage. Reject unauthorized data without advancing the old cursor. Request a stop for work that lost read, model, outbound, or write access and reconcile actual effects. |
| Prepare new instances | Reconcile previous runs and pending actions. Restart affected instances as needed. After a successful handshake, keep candidates in reconciliation until the activation transaction commits. They cannot actively ingest data, accept new work, or send data externally during this period. |
| Activation succeeds | Record the active revision and instance bindings in one transaction. Resume dispatch after commit. Existing work remains subject to both its original grants and current restrictions. Broader permissions never cause historical actions to run retroactively. |
| Activation fails or is interrupted | Restore the last committed active revision and retain persisted revocations. Keep the original instance paused if it cannot resume safely. Rollback also requires preflight checks and approval. It creates a new revision referencing the old snapshot without reinstating revoked permissions. |

Before submitting an outstanding action from an earlier revision, recheck the source revision, target, and effective permissions. Changes to the target, wording, or approval scope require a fresh preview. Preserve receipts for completed effects and reconcile unknown outcomes first.

**需单独处理的变更。** 切换账号须新建账号范围，游标和会话独立。更换项目目录须确认旧写入已停止，重新确认目录和执行权限，开启新会话。迁移数据目录须停机、核对旧写入进程、制作一致备份并验证迁移。每用户服务锁和活动库记录放在数据目录外。活动库记录保存路径和[恢复校验信息](data-model.md#4-queries-retention-and-recovery)。普通重载不能切到空库，也不能解除恢复限制。

## 6. Examples

**Rule preview.** Task creation previews are enabled separately for the Client Team group. Test two reply rules with a fictional message that mentions the user and contains “investigate.” The rule at priority 20 recommends an automatic template reply. The rule at priority 10 requires approval. If preauthorization covers the template, expect one automatic reply and one task creation preview. Adding an “ignore reply” rule at priority 20 reduces the expected reply count to zero and leaves one task creation preview. Neither preflight check actually sends a message.

**Failed activation.** The user revokes project write access and switches executors. If the new instance fails its handshake, the old configuration continues serving other subscriptions and the revocation remains in effect. Until the old workspace writer is confirmed to have exited, no other writer may start in that directory, even if a global execution slot is available.
