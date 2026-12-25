# LPA system architecture and technology decisions

[Project home](README.md) · [Interaction design](DESIGN.md) · [Message protocol](docs/protocol.md) · [Data model](docs/data-model.md) · [Configuration](docs/configuration.md)

**The technology choices are confirmed. Runtime behavior is still a proposal.** Each local user runs one long-lived Go service with one active data directory. The service continues to receive input, wait for approvals, and track work after the user closes the chat window. External tools can exit independently. The core keeps the local records it needs to recover.

## 1. Confirmed technology decisions

The first priority is to determine what took effect before an interruption. The next priorities are to minimize background services and keep plugin development costs low. The table below sets out the decisions for the first release. The [alternatives and conditions for revisiting them](#6-when-to-revisit-the-technology-choices) appear at the end.

| Area | Decision | Rationale and trade-offs |
|---|---|---|
| Core language | **Go** | The core can be [compiled for each target platform](https://go.dev/doc/tutorial/compile-install). [Goroutines](https://go.dev/doc/effective_go#goroutines) can wait independently on events, timers, and pipes. [os/exec](https://pkg.go.dev/os/exec#CommandContext) supports process cancellation. The host must still verify that the process writing to the workspace has exited. |
| Persistence | **SQLite + WAL** | [Transactions](https://www.sqlite.org/transactional.html) commit inputs with their cursors and state changes with the next commands. [WAL](https://www.sqlite.org/wal.html) allows concurrent reads and writes. The database must reside on local disk, with a single writer committing short transactions in sequence. |
| Event dispatch | **In-process event bus + persistent SQLite queue** | The bus carries IDs of committed records and wake-up signals. On restart, the service recovers from the database. The core handles deduplication and retries without a separate message broker. |
| Plugin communication | **Go interfaces for trusted built-in plugins, subprocess stdio + [NDJSON](https://github.com/ndjson/ndjson-spec) for external plugins** | Built-in plugins compile with the core. External plugins can ship independently in other languages without opening a network port. The host manages flow control and process lifecycles. |
| Lark (Feishu) and AI | **Dedicated adapters for lark-cli and Codex CLI, with other AI providers using the consumer protocol** | Adapters translate platform-specific formats so the core handles only protocol messages. Each tool requires version, path, account, and dependency management. |

## 2. System structure and data flow

```text
                    lark-cli          Codex CLI        External plugins
                        ↕                 ↕                    ↕
                  Lark adapter      Codex adapter            stdio
                        └─────────────────┴────────────────────┘
                                          ↕
 User action ──→ app           runtime · Plugin instances
                  │                       ↕
                  └─────────→ dispatch · Intake and delivery
                                ↕                     ↕
                     workflows · Decisions    state · Transactions
                                                      ↕
                                                   SQLite
```

**Message flow.** The Lark source plugin reads new messages incrementally from conversations the user has authorized and converts them into events. After intake, the core asks policy plugins for recommendations. The workflow records separate branches for replies and task creation plans, calling consumers or requesting approval as needed. Each Lark write goes to a single designated action instance. The result returns through the same intake process.

**Task flow.** The core matches creation receipts, Lark change notifications, startup scans, and periodic scans by account and task GUID. A change notification first triggers a request for task details. The workflow registers project work only after verifying the task, resolving the route, and checking authorization. When the consumer returns its work, the result is pending review. See [Task execution and sessions](DESIGN.md#4-task-execution-and-sessions) for dispatch criteria.

### Modules and directories

| Directory | Responsibilities | Provides | Boundaries |
|---|---|---|---|
| [app](src/app/) | Single-instance enforcement, startup and shutdown, configuration checks, local management, and health reporting | Component assembly and user requests to pause, assign, revoke access, request rework, or query status | Never writes to task tables or calls models directly. |
| [protocol](src/protocol/) | Protocol versions, message types, payloads, and correlation fields | Format validation and common error categories | Reads no configuration, environment variables, or databases. |
| [plugin-api](src/plugin-api/) | Plugin manifests, lifecycles, restricted host capabilities, and interaction rules | A shared contract for built-in interfaces and external channels | Exposes no core objects, database connections, or full credentials. |
| [core/runtime](src/core/runtime/) | Plugin registration, instance identity, handshakes, capabilities, health, startup, shutdown, and process cleanup | Available instances, restricted channels, and state change notifications | Never selects business targets or retries actions on its own. |
| [core/dispatch](src/core/dispatch/) | Intake, ordering, concurrency, scheduled wake-ups, and command claiming and delivery | Delivery of committed inputs, commands to designated instances, and collection of results | Cannot decide whether to reply, complete a task, or expand permissions. |
| [core/workflows](src/core/workflows/) | Object state transitions, policy resolution, authorization, approvals, task reconciliation, execution, and recovery | State changes, pending commands, and the next check time based on current state and input | Performs no direct network I/O, starts no processes, and never blocks on a user response. |
| [core/state](src/core/state/) | Sole database write path, transactions, uniqueness and version checks, queries, migrations, and backups | Atomic commits, version-checked updates, queries for due work, and redacted read-only views | Never interprets business intent or runs plugins inside transactions. |
| [plugins](src/plugins/) | Application behavior across six plugin roles | [Plugin inventory, inputs, and outputs](DESIGN.md#2-plugin-responsibilities) | Each plugin gets only the context it needs for the current request. |
| [adapters/lark-cli](src/adapters/lark-cli/) | Lark identity, pagination, CLI invocation, and error translation | A shared adapter for source and action plugins | Grant read and write access separately. Never share a client with unrestricted permissions. |

**Dependencies.** The app assembles concrete implementations. The plugin API depends on the protocol. Plugins depend only on those contracts and authorized adapters. Workflows read state through restricted views and return sets of changes. The dispatcher asks the state store to commit them against the expected versions. A version mismatch triggers a fresh calculation. Plugin callbacks must pass through intake again. They cannot advance the workflow recursively on the same call stack.

Each component of a plugin ID maps to a directory. For example, `source.lark-im` maps to [src/plugins/source/lark-im/](src/plugins/source/lark-im/). [config/](config/) is reserved for shared examples. Keep personal credentials, project paths, caches, logs, sessions, and runtime databases outside the repository. [tests/contracts/](tests/contracts/) covers protocol and permission checks. [tests/scenarios/](tests/scenarios/) covers cross-plugin workflows and recovery from interruptions. Once a directory contains actual files, its zero-byte `.gitkeep` placeholder can be removed.

## 3. Plugin lifecycle

### Service startup and shutdown

| Step | Service behavior | Completion criteria |
|---|---|---|
| 1. Open the data directory | 取得数据目录外的用户级服务锁，核对活动库路径、库身份、控制版本、数据库格式版本、迁移状态及磁盘健康。 | 切换目录不能绕过单实例限制。迁移未完成、活动库被空库替换时停止派发。恢复标记未清或连续性不明时进入[受限恢复](docs/data-model.md#4-queries-retention-and-recovery)，后续步骤不得绕过限制。 |
| 2. Restore runtime controls | 读取活动快照、暂停和撤权，校验候选配置及实际登录身份。 | 身份无法匹配时只允许诊断与修复。受限恢复期间旧授权无效，只有重新授权的只读核查可接触业务数据。 |
| 3. Establish channels | 装配存储、工作流和派发器。先准备审批及结果通道，再初始化依赖这些通道的插件。 | 允许授权范围内的核查及回执处理，禁用新写入。来源可以响应查询，暂不采集事件。 |
| 4. Reconcile outstanding work | 处理已保存的撤权和回执，核对未决动作、活动运行、工作区和已过期审批。 | 外部效果不明的对象继续暂停。满足恢复条件后，无关项目和消息可以独立恢复。 |
| 5. Open the service | 仅对允许恢复的范围启用队列、定时检查、采集和任务扫描。 | 新订阅从激活位置开始。已有订阅依据已确认游标及[自动处理下界](docs/configuration.md#21-subscriptions-and-runtime-controls)恢复。首次任务扫描在派发前预览。 |

If database commits become unreliable, the core must withhold acknowledgments for source batches and suspend new external actions. The UI shows the failure and the time of the last successful commit. A plugin failure blocks only the branches that depend on it. At a minimum, the health view must distinguish recovery, normal operation, partial unavailability, paused writes, and shutdown.

**Graceful shutdown.** Stop collecting new input and dispatching new work. Keep receipt, reconciliation, and cancellation channels open. Let short transactions finish and ask long-running jobs to stop where supported. At the shutdown deadline, flag unresolved operations for reconciliation and retain workspace claims. Finally, close the database and release the service lock. After an unexpected exit, the service follows the same recovery procedure from committed state, without relying on a clean shutdown marker.

### Instance states and host capabilities

A plugin ID identifies an implementation. An instance ID binds an account to a configuration. Every initialization gets a new `generation`, even when the configuration version `configRevision` stays the same. The host discovers only trusted plugins the user explicitly enables. See the [configuration reference](docs/configuration.md) for manifests, instance settings, and configuration changes.

| Instance state | Allowed behavior | Transition conditions |
|---|---|---|
| Inactive | Read the specified manifest without running the plugin. | Once the user enables it, check ID uniqueness, dependencies, versions, settings, and permissions. |
| Initializing | Create a built-in instance or managed subprocess, assign a new generation, and negotiate capabilities. | After identity, protocol, and dependency checks pass, begin reconciliation. A manifest conflict or incompatible version disables the instance and displays the reason. |
| Reconciling | Accept results, query previous runs and actions as needed, and restore cursors. A candidate instance stays here after a successful handshake. | Become ready only after the host verifies the instance and commits the binding between the active configuration and this generation. Keep unresolved tasks on hold individually. |
| Ready | Collect events or accept work within the active scope and concurrency limits. | A transient failure puts the instance in degraded mode. A user pause, upgrade, or shutdown starts draining it. |
| Degraded | Continue health checks and accept in-flight results. Suspend affected capabilities. | Retry reconciliation after backoff. Missing credentials, insufficient permissions, or repeated crashes require user intervention. |
| Draining | 停止领取新工作，接收在途回执，保留原运行的定向查询和取消通道。 | 清理完成或达到期限后停止。未决操作保留对账记录。 |
| Stopped | Accept no new calls. Retain cursors, authorization history, results, and outstanding work. | An explicit resume, upgrade, or policy-driven restart initializes a new generation. |
| Disabled | Record manifest, permission, or handshake errors and reject work. Distinguish this state from a deliberate shutdown in the UI. | Fix the problem and repeat validation before initialization. |

**The host provides four capabilities.** The message channel restricts the types each role can send and receive. Context access is limited to the relevant account, task, and required fields. Private storage holds only rebuildable caches isolated by instance. The core owns cursors, deduplication records, and approvals. Runtime controls provide deadlines, cancellation, health reporting, and redacted logs. If an upgrade encounters incompatible private state, preserve it and flag the need for migration.

运行时控制还提供 [`action.check`](docs/protocol.md#33-approvals-and-external-actions)。内置接口和外部控制帧使用同一条核验路径。它只能验证当前通道已有的投递尝试，不能授予权限。宿主为核验与取消保留处理容量，等待插件或外部工具时不占用数据库事务。

### Channel and process boundaries

- Trusted policy, routing, fixed-template, and local approval plugins run in the core process. Lark source and action plugins invoke the external CLI through an adapter. Independent AI plugins run as subprocesses. The Codex consumer translates the native output of [Codex non-interactive mode](https://developers.openai.com/codex/noninteractive/). A session-start event only establishes a session binding.
- Built-in interfaces and external channels share the same rules for handshakes, capability negotiation, readiness, health, batch boundaries, receipt acknowledgments, and shutdown. External plugins read commands from stdin and write one control record or business message envelope per line to stdout. The two record types must be distinguishable. Control records cannot approve actions or end runs. The host reads stderr separately and redacts sensitive data.
- 宿主将通道绑定到账号、实例及代次，限制帧大小、在途请求数和进度频率。隔离非法输入、超大帧和身份错配。旧代不得领取普通队列命令。迟到回执仅按原命令和外部证据对账，不得授权新操作或覆盖较新结果。
- **排空中的旧代。** 只有仍在线的原通道可接收针对已有运行的定向 `work.inspect` 和 `work.cancel`。宿主主动投递，T5 核对原 `work.start` 的账号、实例、代次和 `runId`。两者有独立的期限及最小控制权限，原执行权限撤销或启动期限已过也能请求停止。不得附加新任务内容、调用模型或恢复写权限。断线后不得按实例名改投新代。只有独立核实了执行归属和查询能力，才可另行对账，否则保留未知状态和工作区占用。
- Use `work.cancel` when the instance supports it. Avoid terminating a shared instance handling multiple jobs. In-process plugins must cooperate with cancellation. If a safe stop is impossible, pause the affected instance and workspace, then perform a controlled restart of the core if necessary. External processes still require directory, network, and credential restrictions. The first release allows only trusted local plugins that the user explicitly enables.

## 4. Event dispatch

### From intake to receipt

| Stage | Core behavior | Recovery after interruption |
|---|---|---|
| Intake | The runtime verifies the channel. The dispatcher validates the protocol. The state store commits a batch of inputs and the proposed cursor in one transaction before the core acknowledges the batch. | The source can reread unacknowledged batches. The core deduplicates committed inputs by envelope ID. |
| Advance the workflow | Fetch unprocessed inputs by business object. The workflow checks versions, branches, and authorization. Commit state changes, input processing status, pending commands, and audit records atomically. | An uncommitted transaction leaves the input pending. A committed transaction prevents the same operation from being generated again. |
| Wake the dispatcher | Publish record IDs to the in-memory bus after commit. Startup, periodic scans, and the earliest scheduled deadline can all wake the dispatcher. | Committed work survives a lost in-memory signal. |
| Claim | Reserve instance capacity, then claim a due command in a short transaction. Assign a delivery attempt number and a short lease. | If delivery has yet to begin, the command can return to the queue after its lease expires. |
| Deliver | 复核对象版本、撤权、身份及期限。必要的飞书回查另发命令。先持久化“可能已投递”标记，再调用实例。动作插件实际写入前还须单次核验。 | 命令可能产生外部效果且已有投递标记时，按结果未知处理。即使核心在调用前崩溃也须对账。 |
| Process receipts | Route results back through intake and match them to the original command. Record delivery acknowledgment, work acceptance, final output, and Lark action receipts separately. | Late or duplicate results cannot trigger a second run. Release dispatch threads and delivery leases while waiting for approval or dependencies. |

For each account, source instance, and subscription, advance one contiguous batch at a time. An out-of-order batch cannot advance the cursor past a gap. If a source cannot replay events after a disconnect, recover visible state from conversation history or task scans and flag any unverifiable periods. The core guarantees recovery only for inputs already persisted.

**投递与撤权。** 在 T5 记录投递标记的同一事务中，检查可能使来源、计划、项目或授权失效的待处理输入。例如已收到撤回但消息视图仍旧，必须先暂停投递，处理撤回并使原动作失效。项目启动还须检查子任务和前置任务的变化。相关对象有待核实变更时，先回查再重新评估。

动作插件在外部写入前通过宿主进行[单次核验](docs/data-model.md#3-atomic-transactions)。T5 之后、核验之前已记录的撤权或来源变更同样会阻止写入。未获答复时本次不写。放行后发生变化时，外部操作可能已经生效，不能保证撤回。按原动作核查实际效果，停止失效的后续工作。超时或重复核验被拒不能证明之前未执行。插件和 CLI 不得自行重试写入，核心按[重投与重试规则](docs/protocol.md#4-delivery-failures-and-compatibility)处理。

### Ordering, concurrency, and backpressure

| Scope | Dispatch rules |
|---|---|
| One message | Serialize updates by account, conversation, and message ID. Reply and task creation branches can wait in parallel. An edit or recall invalidates all unexecuted actions for the old version in both branches. |
| One task | 按账号和任务 GUID 串行推进。只合并重复的回查请求，保留已取得的各版快照。查询期间又有变更时，结束后补查一次。子任务关系或前置任务变化须触发关联任务[重新核实资格](DESIGN.md#updates-cancellation-and-changing-ai-providers)，即使关联任务自身版本未变。 |
| Across tasks | Reads and analysis can run in parallel. Check prerequisites, project concurrency, and the physical workspace. Path aliases, symbolic links, and overlapping directories cannot bypass exclusive write access. |
| Multiple plugins | 给各实例设置有界队列和并发上限，轮流派发。为回执、撤权、单次核验、取消及对账保留容量。普通命令按到期时间和队列位置排序，优先处理等待过久的命令。 |
| Backpressure | At the high-water mark, slow down sources that support rereading and combine progress updates for display as needed. Reserve capacity for final results and control messages. Resume at the low-water mark. Never discard unacknowledged final results. |

Serialization covers only brief state transitions. Even when an AI run takes tens of minutes, the core can process reassignment, revocation, and cancellation for that task. For changes spanning several objects, recheck all relevant versions in one transaction. If any version has changed, discard the stale calculation and recompute from current state.

**Timers and user input.** The core uses each saved check time to resume retries, expire approvals, reclaim leases, and verify dependencies. A timer wakes only the affected object. The workflow checks current state before issuing new commands. After verifying the user's identity, the core sends each local management request through the same intake process with a distinct request ID. Pauses and revocations take priority. Duplicate requests return the recorded decision.

## 5. Recovery and observability

| What expires or times out | Response | What still needs verification |
|---|---|---|
| Delivery lease | Check whether the attempt reached the delivery stage before deciding whether to reclaim the command or reconcile its outcome. | Whether the plugin ran the command and whether the workspace can be released. |
| User approval or command deadline | Block operations that have yet to start and invalidate expired previews. Query or cancel operations already underway. | Whether an external write took effect. |
| Run | Query the run or request a stop. If necessary, ask the user to check the original execution and its changes. | Whether the writer has exited, whether any changes exist, and whether the result is valid. |

Policy evaluation, routing, and read-only queries allow a limited number of retries before the deadline. For transient failures, honor the server's requested delay when available. Otherwise, use exponential backoff with jitter. If an operation could send a message, create a task, incur a charge, or modify a directory, retry with the original business ID only after confirming that it had no effect and authorization remains unchanged. Escalate to the user when retries are exhausted, the outcome cannot be verified, or the tool cannot query it. See [Suggested runtime settings](docs/configuration.md#4-suggested-runtime-settings) for the parameters.

Local transactions cannot cover external platforms. Even if the pre-delivery checks pass, a concurrent change in Lark can still create a conflict. Keep the actual receipt and the reason for the conflict, and stop any follow-up actions that are no longer valid. The [data model](docs/data-model.md#3-atomic-transactions) defines commit boundaries, cancellation before delivery, and when the core can release write access.

Consider the [task creation plan for group message M42](DESIGN.md#5-from-one-group-message-to-two-sessions). The core has verified the parent task and the first subtask. The action to create the second subtask, A4, has no receipt yet. On restart, the service uses the last persisted record to decide what to do.

| Finding on recovery | Core response | What the user sees |
|---|---|---|
| A4 was claimed, but delivery never began. | Recheck the original message, authorization, parent GUID, and plan before requeuing the action. | The third item is waiting to be created. |
| A4 may have been delivered. A lookup finds T102. | Record the missing receipt and verify that T100 is its parent. Keep the original plan and action ID. | All three items exist. Subtasks proceed as their dependencies are met. |
| A4 may have been delivered. Verification confirms that no task was created. | Reuse the original action ID to create only the missing item if the original authorization is still valid. | The first two items remain in place. Creation of the third awaits a retry. |
| A4 may have been delivered. The platform cannot establish the outcome. | Pause creation of the missing item and related dispatch. Let the user check the original task, link an existing item, or confirm that the operation had no effect. | Two items are verified and one awaits reconciliation. No duplicate tasks are created. |
| The original message is recalled during reconciliation. | Stop unexecuted actions, preserve completed writes, and ask the user how to proceed. | Existing items remain traceable. The core never deletes tasks or creates missing ones automatically. |

**Observability.** Records are searchable by account, correlation ID, task GUID, or action ID. The health view shows instance status, the last successful collection time, the age of the oldest pending command, database write wait times, unresolved actions, and workspace claims. Logs retain identifiers, durations, outcomes, and reasons. By default, they omit message bodies, tokens, and artifact contents.

## 6. When to revisit the technology choices

Measure database wait times, external rate limits, and model latency separately before adding infrastructure. The alternatives below document the trade-offs and the conditions that would justify reconsidering them. No migrations are scheduled.

| Alternative | Trade-offs and conditions for reconsideration |
|---|---|
| TypeScript / Node.js | [Asynchronous child processes](https://nodejs.org/api/child_process.html) and [single-executable distribution](https://nodejs.org/api/single-executable-applications.html) are viable. [Type stripping](https://nodejs.org/api/typescript.html) still requires runtime validation. Reassess toolchain costs if maintenance centers on a TypeScript management UI and npm plugins. |
| Python, Rust | Existing Python automation can use [asyncio](https://docs.python.org/3/library/asyncio-subprocess.html) to run as a separate consumer with isolated dependencies. Revisit [Tokio](https://docs.rs/tokio/latest/tokio/process/index.html) if resource limits are clearly defined and the team has Rust maintenance experience. |
| Files, [bbolt](https://github.com/etcd-io/bbolt), [PostgreSQL](https://www.postgresql.org/docs/current/mvcc-intro.html) | Files suit configuration and exports. A key-value store requires the application to maintain indexes for relationships. Reconsider a database service if multiple machines share dispatch duties or writes keep backing up after short transactions have been optimized. |
| [Go shared libraries](https://pkg.go.dev/plugin#hdr-Warnings) | Platform support, build toolchain requirements, and version matching limit portability. A plugin failure can also affect its host. The first release excludes this extension mechanism. |
| [JSON-RPC](https://www.jsonrpc.org/specification), local sockets, HTTP | The existing envelope already supports request correlation, progress, and final results, so plugins can exchange it directly. Use adapters for existing RPC services. Consider sockets or a separate HTTP service if executors must outlive the core and reconnect. |
| [gRPC](https://grpc.io/docs/what-is-grpc/core-concepts/), [NATS JetStream](https://docs.nats.io/concepts/jetstream) | Consider gRPC for strongly typed bidirectional streaming across machines. Revisit a message broker if several independent subscribers need durable replay. That also requires keeping database commits and message publication consistent. |

**Background service dependencies.** The core can ship independently. Each enabled CLI still needs its own runtime. For example, a background process on macOS might fail to find the runtime for a Lark CLI installed through a Node version manager. Integration tests must verify startup paths, credentials, and graceful degradation without loading interactive shell settings. See the [roadmap](ROADMAP.md) for other planned checks.
