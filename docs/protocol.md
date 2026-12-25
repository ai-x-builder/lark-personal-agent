# Unified message protocol

[Project overview](../README.md) · [Plugin responsibilities](../DESIGN.md#2-plugin-responsibilities) · [Runtime](../ARCHITECTURE.md#3-plugin-lifecycle) · [Configuration reference](configuration.md)

**Protocol 1.0 proposal · Pending implementation.** A message is a record exchanged between the core and a plugin. A Lark (Feishu) chat message is one kind of payload. Built-in interfaces and external processes use the same contract. External plugins exchange business messages as UTF-8 JSON, one envelope per line. The receiver distinguishes control records from business records. Adapters translate native CLI input and output.

[Envelopes and identifiers](#1-three-message-kinds-one-envelope) · [Chat and task payloads](#2-standard-payloads) · [Message catalog](#3-message-catalog) · [Failures and compatibility](#4-delivery-failures-and-compatibility) · [Example trace](#5-group-message-trace)

## 1. Three message kinds, one envelope

| Kind | Direction | When to use it |
|---|---|---|
| Event `event` | Source instance → core | Report an observation, such as a new group message or a signal that a task may have changed |
| Command `command` | Core → one bound plugin instance | Request verification, a decision, routing, work, approval, or an action |
| Result `result` | Instance that received the command → core | Report acceptance, progress, a decision, or a final outcome. Each result must reference the original command |

Only the core can dispatch commands. One event can start several independent branches. Each command goes to a single instance so two plugins cannot both respond to the same request. To consult multiple policy instances, the core sends each a separate evaluation command.

### 1.1 Envelope fields

| Field | Type and requirement | Meaning |
|---|---|---|
| `version` | Required string | Major and minor protocol version, initially `1.0` |
| `id` | Required string | Unique ID of a logical message. Redelivery preserves the ID |
| `kind`, `type` | Required enum and string | Message kind from the table above and the specific message type defined in section 3 |
| `from`, `to` | Required instance IDs | One endpoint is `core`. The host verifies identity against the actual channel and rejects impersonation |
| `scope` | Required object | Platform, tenant ID, and account owner's ID. This scope applies to all queries, deduplication, and sessions |
| `subject` | Required object | Object kind and stable ID. Use the chat and message IDs for a message, the GUID for a task, and the plan and node IDs for a task awaiting creation |
| `occurredAt` | RFC 3339 时间，必填且带时区 | 事件发生时间。未知时用观察时间并注明来源，不能代替原消息创建时间。命令记录生成时间。 |
| `receivedAt` | 仅宿主入站记录必填，RFC 3339，带时区 | 不属于传输信封。插件发送事件或结果时省略。宿主记录首次成功收件的时间，出站命令也不带此字段。 |
| `correlationId` | Required string | Trace ID for one workflow. Independent sources may have distinct trace IDs. The core links their records by business object |
| `branchId` | String, required after branching | Identifies the current objective. Stays the same from the first routing request for this branch through the final receipt |
| `causationId` | String, required for derived messages | ID of the message that directly triggered this one. Independent source events may omit it |
| `inReplyTo` | String, required for results | ID of the command being answered. Progress and final results can refer to the same start command |
| `deadline` | Timestamp, required for commands | No new work may start after this time. Verify the outcome of work already underway |
| `payload` | Required object | Type-specific data. Include only the authorized fields needed for the request |
| `extensions` | Optional object | Group extension fields by plugin ID. Extensions must not carry credentials, override targets, or expand permissions |

The delivery record tracks the attempt count, next retry time, and queue lease expiry. These values may change on redelivery. The original envelope and payload stay unchanged. A result must come from the instance named in the original command and match its account, request ID, and expected result type.

**收件时间和去重。** 事件和结果按 `scope` 与 `id` 查重。内容摘要只覆盖不可变信封和载荷，排除宿主的 `receivedAt` 和传输层元数据。插件不能指定宿主时间。同内容重投返回原确认，保留首次时间。若入库失败未留下记录，由下一次成功收件写入。命令的投递及确认时间另记在投递尝试中。

### 1.2 When to reuse identifiers

| Identifier | What it identifies | When it changes |
|---|---|---|
| `id` | One protocol record | Each new event, command, and progress update has its own ID |
| `revision` | Content version of a business object | Changes only when the content changes. Reading the same content again preserves the version |
| `branchId` | One independent objective, such as replying or creating tasks | Two objectives from the same event have separate IDs and can finish independently |
| `planId`, `nodeId` | A task creation plan submitted for approval and one stable node in it | Reordering the display preserves node IDs. Content changes require a new plan version and fresh approval |
| `approvalId` | One approval request for a specific version and scope | Issue a new ID after an edit, when resubmitting an expired request, or when the target changes |
| `runId` | One consumer run | 同一运行的重投沿用原 ID。对账确认需要新一轮工作并实际登记时才分配新 ID。 |
| `sessionRef` | An external session reference owned by a consumer instance | The same task can reuse it across runs. Changing the account, project, instance, or permission boundary rules out direct reuse |
| `actionId` | One external effect and its idempotency key | Reuse it for status checks and safe retries. Use a new ID for another message or another subtask |

**Example.** Redelivering a group message preserves its original message ID. If the sender types the same text again, Lark assigns a new message ID. Never merge records solely because their text or titles match or their timestamps are close. A trace ID helps explain how records relate. Deduplication still requires business identifiers.

## 2. Standard payloads

### 2.1 Chat messages

| Fields | Requirement | Examples and handling |
|---|---|---|
| `chatId`, `chatType`, `messageId` | Required | Chat ID, direct chat `p2p` or group chat `group`, and original message ID |
| `senderId`, `senderType` | Required for ordinary messages | Stable ID within the account scope and sender type (user, app, or system). Never identify the account owner by display name alone |
| `contentType`, `text` | Type required for ordinary messages, body required for text | Preserve the original text. Other content may include access-controlled references. Do not automatically download the content or send it to a model |
| `mentions` | List of IDs when known | An empty list confirms there were no mentions. An absent field means the mentions are unknown. A “mentions me” rule requires an explicit mention of the account owner |
| `threadId`, `replyToId`, `rootId` | Include when available | Preserve the thread, the message directly replied to, and the root message, respectively. Reply to the original message by default |
| `revision`, `createdAt`, `editedAt` | Revision and creation time required, edit time optional | Prefer a reliable source revision. If the order of revisions is unclear, fetch the current content again |
| `sourceRef` | Optional | A link the account owner can use to open the original message. Check authorization before sharing it across chats or sending it to an AI |

A recall requires only the chat ID, message ID, revision if available, and recall time. An older message arriving late must never overwrite a recall record. See [message handling](../DESIGN.md#3-subscriptions-and-message-handling) for how edits affect pending and completed actions.

### 2.2 Task snapshots and draft creation plans

| Field group | Task snapshot | Constraints |
|---|---|---|
| Identity and version | `taskId`, `revision`, `observedAt` | The ID is the Lark task GUID. The snapshot must indicate when it was read and whether it is complete |
| Requirements | `title`, `description`, `dueAt` | Title is required. Include the description and due date when available |
| Relationships | `listIds`, `parentId`, `childIds`, `childrenComplete` | Indicate whether the full set of subtasks was retrieved. The account owner's to-do list alone cannot rule out other subtasks |
| Assignment | `assigneeIds`, `myStatus`, `status` | `myStatus` distinguishes incomplete for me, completed by me, not assigned to me, and unknown. Record the overall task status separately |
| 可见性和扫描归属 | `availability`, `scanId`, `batchSeq`, `originRef` | 区分可见、确认删除、拒绝访问和未知。扫描快照即使不完整也须携带[扫描与批次标识](#31-sources-and-verification)。能够关联建任务计划时提供来源标记。 |

For an inaccessible or deleted task, or a partial snapshot, provide only the ID, observation time, availability, and other known fields. Missing fields mean unknown. Never use them to erase existing data or infer completion. LPA stores dependencies and execution progress separately. Lark's parent task and subtask hierarchy does not determine execution order.

**Draft creation plans** include the source message reference, plan ID and version, and each node's stable ID, title, description, task list, assignees, due date, and prerequisites. A subtask under a new parent references the parent node in the plan. A subtask added to an existing parent references its verified Lark GUID. See [task execution and sessions](../DESIGN.md#4-task-execution-and-sessions) for validation rules and when to freeze the plan.

## 3. Message catalog

The tables below specify what each type must convey in addition to the envelope. Commands normally require one final response. A plugin may send multiple progress updates and snapshot batches. Invalidating an approval request requires only a delivery acknowledgment. A message name such as `work.start` identifies an interaction step. A capability such as `reply.compose` names the work requested. An action such as `im.reply` identifies the authorized external effect.

### 3.1 Sources and verification

| Type | Kind | Content and handling |
|---|---|---|
| `im.received`, `im.edited`, `im.recalled` | Event | Message or recall marker from section 2.1. Deduplicate by account, chat, original message, revision, and event type |
| `im.refresh` → `im.snapshot` | Command → result | Look up the original message ID and return its current revision, availability, and authorized content. Use this for pre-execution checks and out-of-order recovery. A snapshot must never trigger another automatic reply |
| `task.changed` | Event | 任务 GUID、变更信号和可用的版本号。只触发核实。缺失的中间内容不能由通知数量推断。 |
| `task.refresh` | Command | 按 GUID 查询单个任务，或扫描当前账号分配给自己的未完成任务。指定需核实的关系。扫描另带 `scanId` 和订阅 ID。 |
| `task.snapshot` | Event or result | 独立同步发事件，查询返回结果。单任务查询以该结果结束。扫描时每条快照携带 `scanId` 和从 1 起连续的批号 `batchSeq`。 |
| `task.scan-finished` | Event or result | 携带 `scanId`、订阅 ID、扫描范围、总批数 `batchCount`、原始条数 `itemCount`、完整标志、错误和续传位置。扫描命令以此作为最终结果。 |

**扫描批次。** `scanId` 在账号内跨订阅唯一，由发起扫描的核心或来源分配。首次登记时绑定来源实例、订阅和覆盖范围，各批和结束记录须与绑定一致。每批至少一条快照。内置接口和外部通道均须提交批次信息，包括 `scanId`、`batchSeq`、订阅 ID、覆盖范围、有序的 `inputIds` 和候选游标。内置接口随快照提交，外部通道以 `recordKind=control`、`type=scan.batch-end` 的控制帧提交并结束一批。

输入 ID 须唯一且与本批信封逐一匹配。未完整收到一批时不确认，重投沿用批号、输入 ID、顺序和内容。跨批次同一任务的不同观测各有自己的输入 ID。

**确认和完成。** 来源按账号、实例和订阅提交候选游标，宿主仅在连续批次持久化后确认推进。结束记录中的 `batchCount` 等于末批序号，`itemCount` 包含跨批重复的 GUID。成功的空扫描两项均为 0。结束记录只表示来源已结束，宿主还需按[批次合并规则](data-model.md#21-configuration-instances-and-ingestion)判定扫描完成。

**Business deduplication.** The account, chat, original message, and objective together identify one branch record. A branch can succeed automatically at most once, even if the same revision arrives as both a new message and an edit. The reply branch has one send action. The task creation branch has one plan, with one action per node. If an operation's outcome is unknown, suspend any replacement operation on that branch.

### 3.2 Policy, routing, and consumers

| Type | Kind | Content and handling |
|---|---|---|
| `policy.evaluate` → `policy.decided` | Command → result | Given the current object, its revision, and the rule set version, return the rule ID, priority, rationale, decision, required capability, and constraints for each objective. Evaluate replies and task handling independently for a message. For a task, choose whether to summarize, wait, execute, or stop |
| `route.resolve` → `route.resolved` | Command → result | Given the branch, capability, allowed candidates, and required matching criteria, return a single instance, project reference, and rationale, or report no match, a conflict, or unavailability |
| `work.start` | Command | `runId`, branch, capability, input revision, necessary context, permission scope, and deadline. Project work also includes a project reference, task GUID, and optional prior session reference |
| `work.accepted`, `work.progress` | Result | Run ID, monotonically increasing sequence number, current stage, and optional session reference. Long runs report acceptance first. Short runs may return a final result immediately |
| `work.finished` | Result | Run ID, final sequence number, outcome, and capability-specific outputs. Outcomes are success, needs more information, failure, or canceled. Accept only one valid final result per run |
| `work.inspect`, `work.cancel` → `work.status` | Command → result | 用原 `runId` 查询或停止一次运行。每个命令有独立 ID 和期限，结果引用该命令。返回 running、canceling、stopped、finished 或 unknown。finished 须附可验证的最终结果引用。旧代只允许[针对已有运行的定向命令](../ARCHITECTURE.md#channel-and-process-boundaries)。 |

| Consumer capability | Allowed inputs | Successful output | Must never trigger automatically |
|---|---|---|---|
| `reply.compose` | Required excerpts from the original message, a template, or tone guidance | Editable plain-text draft | Sending the message or changing the recipient |
| `task.plan` | Authorized requirements, optional parent task, and permitted task lists | Structured draft task tree | Creating, assigning, or modifying Lark tasks |
| `project.execute` | Verified task instructions, designated project and permissions, approved summaries of dependencies | Work summary, verification results, artifact references, and optional session reference | Replying to a group, pushing to a remote repository, or marking a Lark task complete |

Consumers must return proposals to the core for reevaluation. A run that modifies local files requires write permission before it starts. If a completed run needs more information, start a new run when the user responds and preserve the previous records.

**Recovering the same run.** On receiving a duplicate `work.start`, the consumer replays the latest saved result for that run with its original result ID and sequence number. If the original execution cannot be verified, keep the run pending verification and do not start it again. Use `work.inspect` to recover a missing final result and save it with the original run. Report a run as stopped or finished only after verifying that execution has ended. For a run with write access, also verify the changes already made before releasing exclusive write access to the workspace.

### 3.3 Approvals and external actions

| Type | Kind | Content and handling |
|---|---|---|
| `approval.request` | Command | Approval ID, branch, source revision, operation type, full preview, target, scope of authorization, expiry time, and preview version |
| `approval.decided` | Result | Approval ID, account owner's identity, preview version, decision, and decision time. The owner may approve, reject, or submit edits. Edits include the base version, changed fields, and new values. Immediately invalidate the old request and generate a new preview after validation |
| `approval.invalidate` | Command | Invalidated approval ID and reason. The core revokes authorization before asking the interface to remove the old request |
| `action.execute` | Command | 核心指定 `actionId`、动作类型、固定目标、已批准参数、授权引用及输入版本。插件实际写入前须通过下文的 `action.check`。 |
| `action.inspect` | Command | Query by original action ID, known external IDs, and correlation markers. Never repeat the action as part of the query |
| `action.receipt` | Result | 必带原 `actionId`、结果 `outcome`、观察时间 `observedAt`。执行回执还须回传投递上下文中的 `attempt`。查询回执以 `inReplyTo` 指向查询命令。两种回执均按下表校验。 |

| `outcome` | 证据及字段 | 核心处理 |
|---|---|---|
| `success` | 必须满足下方对应动作的成功证据。需要外部 ID 时传 `externalId`，实际完成时间已知时传 `completedAt`。 | 缺少必要证据时不得认定成功，转入核对。同一效果只记一次。 |
| `confirmed failure` | 必须带[失败信息](#4-delivery-failures-and-compatibility)，说明能否确认未执行。`externalId` 和 `completedAt` 仅在已知时提供。 | 只有确认无效果、原尝试已结束且授权仍有效时才可按原动作安全重试。 |
| `unknown` | 记录未决原因及已有线索。允许缺少 `externalId` 和 `completedAt`，不得用占位值或观察时间代填。 | 保留原动作并阻止替代写入。查询和迟到回执按原动作合并，未知不能覆盖已核实的成功。 |

**Authorization scope.** Authorization binds the owner's account, action, target, exact content, source revision, and validity period. If two approval channels respond concurrently, accept only the first valid decision. After validation, record the decision and the authorized pending operations atomically. Retries reuse the action ID. A single decision cannot authorize an additional operation. Approval of a whole task tree covers exactly the frozen list of nodes. Missing nodes can be created individually. New nodes require fresh approval.

预览过期或被撤销后立即关闭请求，迟到的决定无效。写入前核实来源、目标和当前授权。

**写入前核验。** `action.check` 是宿主提供给动作插件的受限操作。它只核验已有授权，不能批准新操作、代替投递确认或生成业务回执。内置插件调用宿主接口。外部插件在原通道使用控制帧，业务信封仍遵守第 1 节的三种 `kind`。

| 控制帧 | 必需信息 |
|---|---|
| 宿主随投递提供的上下文 | `recordKind=control`、`type=action.context`、`commandId`、`attempt`、`generation`。与本次 `action.execute` 配对，重试时不改原信封。 |
| 插件 → 宿主 | `recordKind=control`、`type=action.check`、上下文中的三个标识、`actionId`、授权引用及拟写入的动作类型、目标和参数。 |
| 宿主 → 插件 | `recordKind=control`、`type=action.checked`、相同的命令、尝试、代次和动作标识、`allow` 或 `deny` 及原因。 |

插件在即将调用外部写接口时发起核验。仅接受原通道上匹配当前请求的首次放行，随即按核验内容调用一次，不缓存、不转交、不自行重试。拒绝、超时、断线或错配时本次不得写入。若能回报，按已掌握的证据返回回执。核验前后的并发变化按[投递与撤权](../ARCHITECTURE.md#4-event-dispatch)处理。

| Action type | Fixed target and required parameters | Evidence of success |
|---|---|---|
| `im.reply` | Chat, original message, threading mode, and full reply text | Returned or verified ID of the sent message |
| `task.create` | Plan node, title, task list, assignees, and other approved fields | Lark task GUID |
| `task.create-child` | Verified parent GUID, child node, and approved fields | Subtask GUID and verified link to its parent task |
| `task.report` | Task GUID and a progress summary approved for sharing | Write receipt or verifiable progress record |
| `task.complete` | Task GUID confirmed by the owner and current revision | Read the task back from Lark to confirm the relevant completion status |

## 4. Delivery, failures and compatibility

The core uses at-least-once delivery internally. Plugins must recognize redelivery. End-to-end exactly-once delivery cannot be guaranteed across local and external systems. The core enforces [concurrency and recovery rules](../ARCHITECTURE.md#4-event-dispatch). The state store enforces [transaction boundaries](data-model.md#3-atomic-transactions).

- **Receipt acknowledgments** confirm receipt only. If a record with the same scope and ID carries different content, isolate the conflict and preserve the original record.
- **重复投递与安全重试。** 重投时只返回原有运行或动作的已核实状态，结果未知时只能查询，不得用写入探测。对 `action.execute`，核心确认原尝试已结束且无效果，并复核授权后，才可保留原命令和动作 ID，使用新尝试号重新核验。该命令的 `request.failed` 同样要回传原 `attempt`。按原命令、尝试号和实际通道代次匹配执行结果，旧尝试的失败或未知不能关闭新尝试或触发重试。
- **Late results** must be checked against the original command. Older progress updates, invalidated approvals, and receipts from earlier instance generations cannot overwrite newer state. Still record any external effects that actually occurred.
- **Previews and historical replays** recompute decisions only. Disable external writes, model calls, and project execution. Manual reprocessing must also respect deduplication rules.

| Error category | Handling |
|---|---|
| Invalid parameters, incompatible protocol, or undeclared type | Isolate the record and identify the offending field or version. Do not retry automatically |
| Insufficient permissions, project conflict, or unavailable dependency | Pause the affected branch until the issue is resolved or the owner makes a choice |
| Temporary network error or rate limit when the server has confirmed it did not accept the request | Respect the server's retry delay. Use bounded retries with backoff, then request manual review |
| Stale source revision, reassignment, or recall | Invalidate the old authorization and verify again or stop |
| Unknown external outcome | Verify the original run or action. Do not create a replacement operation |

Failure results include an error category, stable error code, redacted explanation, whether the plugin can confirm that the operation never ran, and an optional suggested retry time. If a plugin accepted a command but cannot produce the expected business result, it returns the generic result `request.failed`. The core decides whether to retry based on the risk of side effects. A retry suggestion from a plugin does not authorize a retry.

**Versioning.** Adding optional information may increment the minor version. Older consumers can ignore irrelevant extensions. Removing or renaming fields, changing their meaning, or adding required fields requires a new major version. Stop the affected branch on an unknown action, authorization rule, state, or required capability. When restoring historical records, retain their original protocol version. Never use newer rules to reauthorize old actions.

本稿完善尚未发布的 1.0，未假设已有运行数据。握手须确认双方支持所用的批次、核验和回执格式。已发布版本变更必填字段或语义时按上述主版本规则处理。历史信封保留原始版本及内容，读取时单独解释宿主时间，不用当前时间补造原始证据。缺少批次或动作证据时按[恢复规则](data-model.md#4-queries-retention-and-recovery)重新核实。

## 5. Group message trace

In the [fictional Client Team example](../DESIGN.md#5-from-one-group-message-to-two-sessions), Lin mentions the account owner in the group chat. The source plugin emits one event. The first table shows the input. The trace that follows covers only the reply branch.

| Envelope or payload field | Example input |
|---|---|
| Version, kind, type, ID | `1.0` · `event` · `im.received` · `E01` |
| Source → target | Lark message source instance `im-personal` → `core` |
| Platform, tenant, account owner | Lark · `TEN1` · `U1` |
| Subject | Chat `G8`, message `M42` |
| 事件发生时间与宿主收件时间 | 信封 `occurredAt=2026-06-08T09:00:00+08:00`，宿主另记 `receivedAt=2026-06-08T09:00:05+08:00` |
| Correlation and causation | `correlationId` is `C01`. This independent source event has no upstream command |
| Chat and author | `G8` · `group` · `M42` · revision `1` · user `U2` · mentions `U1` |
| Content | Text message “The login screen sometimes goes blank. Please investigate and add a regression test.” Creation time matches occurrence time |

**Tracing the reply branch.** All messages below carry the correlation ID `C01`. Starting with `Q02`, they also carry the branch ID `B1`. The last row is an action result. Never process it as a new user message.

| ID | Type | Direct cause | In reply to | Key details |
|---|---|---|---|---|
| E01 | `im.received` | None | None | Original message M42 |
| Q01 | `policy.evaluate` | E01 | None | Evaluate revision 1 of the message |
| D01 | `policy.decided` | Q01 | Q01 | Handle the automatic reply and approval for task creation independently |
| Q02 | `route.resolve` | D01 | None | Request a fixed-template reply |
| D02 | `route.resolved` | Q02 | Q02 | Select the template instance |
| Q03 | `work.start` | D02 | None | Generate the text from the trusted template |
| D03 | `work.finished` | Q03 | Q03 | “Got it. I’ll take a look.” |
| Q04 | `action.execute` | D03 | None | 核心复核原消息和授权，投递 A1。插件通过 `action.check` 后回复 M42。控制帧不改变业务因果链。 |
| D04 | `action.receipt` | Q04 | Q04 | `actionId=A1`、`attempt=1`、`outcome=success`、`externalId=M43`、`observedAt=2026-06-08T09:00:08+08:00`。 |

If Q04 was delivered but D04 has not arrived, the core issues a new command to inspect the original action A1. The query result answers the new command and still references A1. Even if D04 arrives later, the core records only one success for A1.
