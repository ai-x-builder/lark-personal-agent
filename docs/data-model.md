# SQLite data model and transaction boundaries

[Project overview](../README.md) · [Architecture](../ARCHITECTURE.md) · [Configuration](configuration.md) · [Message protocol](protocol.md) · [Acceptance criteria](../DESIGN.md#6-acceptance-criteria)

**v0.1 · Draft logical model.** The proposed tables and fields define data ownership, relationships, and constraints. The physical schema, indexes, and migrations have yet to be implemented. Lark (Feishu) owns the tasks. LPA stores local snapshots, execution intents, and evidence of external effects for reconciliation.

## 1. Tracing a message to a result

In the [group message M42 example](../DESIGN.md#5-from-one-group-message-to-two-sessions), reply branch B1 produces send action A1. Task creation branch B2 writes plan P7 to Lark after approval H7. Starting from subtask T101, you can find its plan node N1 and trace runs R1 and R2 to their shared session S1.

    M42
     ├── B1 ── A1 ── M43
     └── B2 ── P7 (H7)
                      ├── N0 ── A2 ── T100
                      ├── N1 ── A3 ── T101 ── S1 ── R1, R2
                      └── N2 ── A4 ── T102 ── S2 ── R3

The lines represent associations. Messages and existing Lark tasks have a many-to-many relationship. For a task assigned directly to the user, the record can start at T101. There is no need to fabricate a source message, approval, or creation plan.

### 1.1 General conventions

- **Scope.** `scopeId` identifies a stable combination of platform, tenant, and user account. Unless a record is explicitly global, its primary keys, unique keys, and cross-table references include this scope. Changing an account alias must leave the scope unchanged.
- **Identifiers and time.** Treat business IDs as opaque strings. Keep Lark GUIDs separate from protocol message IDs. Store timestamps as UTC milliseconds and convert them to timestamps with a time zone at the protocol boundary. Use an increasing local sequence number to break ties between queue entries due at the same time.
- **Versions.** The external `revision` tracks source content. Use `rowVersion` for local concurrency checks and `configRevision` to identify the configuration in effect at the time. When source revisions cannot be compared, read the current state again. Never overwrite it based on notification arrival order.
- **Representation.** Use explicit fields for relationships, queries, state, authorization scope, and uniqueness. Use versioned JSON for variable payloads, frozen previews, and snapshots. Store only access-controlled references to large files. The tables below omit common creation time, update time, and scope fields.
- **Database constraints.** Enable and verify [foreign keys](https://www.sqlite.org/foreignkeys.html) on every connection. Use [partial unique indexes](https://www.sqlite.org/partialindex.html) for conditional uniqueness. The single writer checks constraints that unique keys cannot express, such as overlapping directories and graph cycles, within the same transaction.

## 2. Persistent records

The 26 logical tables are grouped by purpose. Check [ingestion](#21-configuration-instances-and-ingestion) for subscription checkpoints, [queues](#22-inbox-and-outbox) for delivery attempts, [authorization](#23-messages-branches-authorization-and-external-effects) for approved scope, [task hierarchy](#24-task-hierarchy-and-dispatch-eligibility) for parent-child links, and [runs](#25-consumer-runs-and-sessions) for workspace claims.

### 2.1 Configuration, instances, and ingestion

| Table | Primary key and key fields | Constraints and purpose |
|---|---|---|
| `store_meta` | 全库单行，`databaseId`、`controlRevision`、恢复状态 | 与数据目录外的[活动库记录](#4-queries-retention-and-recovery)核对。控制版本独立于配置版本，不保存授权内容。 |
| `config_revisions` | Global configuration revision, format version, snapshot without secrets, source digest, activation time | Snapshots are immutable. At most one revision is active. Rollback creates a new revision referencing the original, preserving access to earlier records. |
| `runtime_controls` | Control ID, target type and ID, scope of pause or revocation, operator, reason, start and end times | Runtime restrictions persist independently of configuration until the user explicitly lifts them. Look up all active restrictions by target. |
| `plugin_generations` | Instance ID and generation, plugin ID, release version, configuration revision, capabilities, runtime state, start and stop times | Each initialization creates a generation. At most one generation per instance can accept new work. Older generations retain links to outstanding receipts. |
| `checkpoints` | 来源实例、订阅 ID、订阅目标、首次激活边界、已提交游标、自动处理下界 `autoFrom`、上次成功时间、行版本 | 游标和下界各自单调前进。更换聊天须新建订阅，更换身份须新建账号范围。恢复时将[边界选择](configuration.md#21-subscriptions-and-runtime-controls)、游标、解除暂停和审计一次提交。 |
| `task_scans` | `scanId`、来源实例、订阅、覆盖范围、扫描序号、起止时间、结束记录、预期批数和原始条数、已合并批数、完成标志、错误 | 只有完整且未被更新扫描取代的扫描可用于比较。中断、缺批、冲突或失败均保留已有任务状态。 |
| `scan_batches` | `scanId` 和 `batchSeq`、有序输入 ID 列表、内容摘要、原始条数、候选游标、合并状态 | 每批唯一，引用对应扫描。未处理完的输入由 `inbox` 追踪。同键同内容重放只确认，异内容隔离并暂停该扫描。 |
| `scan_members` | Scan ID and task GUID, observed revision | Record a task only once across pages. Compare with the last complete scan to identify items for reconciliation. Absence does not establish completion. |

**完成一次扫描。** T1 按[扫描批次协议](protocol.md#31-sources-and-verification)保存完整批次及其输入。分批确认收件不会直接完成扫描。T2 合并每条快照时同步更新成员及输入处理标志。同一 GUID 出现在多批时，各批均须处理，成员仅一条，并按版本规则保留最新已核实状态。

处理某批最后一条输入时，T2 将该批从未合并改为已合并，只计一次。处理结束记录和每次完成一批时都检查完成条件。结束记录须成功、完整、范围一致且无冲突，批号集合须恰为 1 到 `batchCount`，每批都已合并且原始条数之和等于 `itemCount`。只有两项均为零且无批次时才接受空扫描。在同一事务中首次标记完成并登记一次与上次完整扫描的比较。重启后从未处理输入继续，不按成员数推断页数。

### 2.2 Inbox and outbox

| Table | Primary key and key fields | Constraints and purpose |
|---|---|---|
| `inbox` | 输入 ID、来源、原始信封或用户操作引用、实例和代次、内容摘要、首次 `receivedAt`、业务对象、关联和命令 ID、收件序号、处理状态，扫描输入另存 `scanId` 和 `batchSeq` | 保留协议信封 ID，用户操作经身份核实后独立编号。按[收件去重规则](protocol.md#11-envelope-fields)比较，同内容返回原确认，冲突隔离并保留原件。 |
| `outbox` | Command ID, immutable envelope, instance, branch, configuration revision, run or action reference, deadline, earliest delivery time, state, current attempt number, lease owner and expiry | One ID identifies one payload and one target instance. Redelivery retains the command ID. Checking the original operation creates a new query command. |
| `delivery_attempts` | 命令 ID 和尝试号、服务启动 ID、目标代次、领取时间、投递标记、写入核验决定与时间、确认、结束时间、错误 | 先持久化投递标记再调用插件。每次尝试最多放行一次。旧尝试不能更新新租约，已经发生的效果仍归原动作。 |
| `audit_log` | Audit sequence, correlation ID, object, branch, actor, rule and configuration versions, previous and new states, reason, evidence reference | Record approval conflicts, quarantined inputs, tighter permissions, manual reconciliation, and state changes. Omit business content by default. |

**Queue states.** Pending delivery → Claimed → Possibly delivered → Awaiting result → Closed. A short command can return a final result immediately. Other states include Pending retry, Pending reconciliation, Canceled, and Quarantined. A lease protects one delivery attempt. Once a plugin has received a command, waiting for the user or a long-running task frees the delivery worker. A missing final result alone does not authorize redelivery.

### 2.3 Messages, branches, authorization, and external effects

| Table | Primary key and key fields | Constraints and purpose |
|---|---|---|
| `chat_messages` | Chat ID and original message ID, author, thread, current revision, body or reference, recall flag, latest input ID | Keep one current view per message. After recall, keep minimal identifiers so late messages cannot revive the original branch. |
| `branches` | Branch ID, object, processing goal, current input revision, configuration used, rule rationale, state, wait condition, next check time | Each source object and goal has one automatic branch. Edits update that branch. Explicit additional requests from the user can receive separate IDs and audit records. |
| `approvals` | Approval ID, branch, target, content and scope, source and preview revisions, expiry, decision, user identity and time | At most one valid approval per branch and preview. A pending request can become approved, rejected, invalidated, or expired. |
| `actions` | 动作 ID、分支、操作、目标、冻结参数、效果键、授权依据、状态、可选外部 ID、回执引用 | 每个业务效果最多生效一次。查询与重试须关联原动作。按[回执证据](protocol.md#33-approvals-and-external-actions)判定结果，未知期间禁止替代写入。 |
| `message_tasks` | Chat ID, original message ID and task GUID, reason for the link, source node, approver | Multiple messages can refer to one task. Manually linking an existing task requires no external action. |

**Effect keys.** For automatic replies, use the original chat, message, and reply target. For task creation, use the plan and stable node ID. A separately authorized resend or an additional node represents a new intent. Never overwrite frozen parameters. A new approval may replace a version only after it has been invalidated and delivery has been ruled out. Changing a version number cannot bypass deduplication for a successful or unresolved operation.

### 2.4 Task hierarchy and dispatch eligibility

| Table | Primary key and key fields | Constraints and purpose |
|---|---|---|
| `plans` | Plan ID and revision, source branch, approval record, frozen content, state, reconciliation time | One automatic task creation branch has one plan ID across edits. Only one revision can be executing. Block dispatch for the entire batch until all node relationships are verified. |
| `plan_nodes` | Plan ID, revision and node ID, parent node or existing parent GUID, task fields, prerequisite nodes, current action reference | Node IDs survive reordering. Check the hierarchy and dependency graphs separately for self-references, missing nodes, and cycles. |
| `node_bindings` | Plan ID and stable node ID, first effective revision, creation action ID, Lark GUID, evidence of the link, verification status | For newly created objects, node and GUID form a one-to-one mapping. Reference an existing parent without creating another binding. Preserve mappings for created nodes across revisions. |
| `tasks` | Lark GUID, title, description, source revision, parent GUID, task lists, user assignment, overall status, visibility, child-list completeness flag, last verification sequence | Store the current Lark view. If the external parent is hidden, keep its GUID and flag incomplete relationships. Look up children by parent GUID. |
| `task_dependencies` | 任务 GUID、前置任务 GUID、来源计划、关系状态 | 独立于父子关系，仅飞书确认完成后才满足依赖。按前置 GUID 反查受影响任务，重开、删除或不可见均触发复核。 |
| `task_dispatch` | Lark GUID, execution intent sequence, latest requirements summary, user-selected project, routing outcome, reason for waiting, next check time, intent sequence of the most recently registered run | Keep one dispatch record per task. Update the intent on initial eligibility, material changes, reopening, or a user request for rework. Synchronization, comments, and receipts alone leave it unchanged. |

**Notifications that arrive before receipts.** Store the external GUID and any verifiable source marker. If the task might belong to an unfinished plan, retain the candidate link and hold potentially conflicting objects. Never link by title alone. Once evidence is available, create the mapping, record the action outcome, link the message, and schedule relationship checks in one transaction. Refer conflicting evidence to the user.

**版本和意图。** 每次按 GUID 回查均保存请求序号。较早扫描不能覆盖较新的单项核查，版本不可比较且结果冲突时重读详情。按[需求变更规则](../DESIGN.md#updates-cancellation-and-changing-ai-providers)在 T2 保存已核实版本、来源证据和历史缺口。按相邻已核实内容判定实质变化，不以文本摘要全局去重。重复和迟到旧版本不推进意图序号。活动运行期间只保留最新有效待办，历史修订记入审计。

### 2.5 Consumer runs and sessions

| Table | Primary key and key fields | Constraints and purpose |
|---|---|---|
| `runs` | Run ID, branch, capability, optional task GUID, intent sequence, input revision, project, instance, authorization basis, configuration revision, session reference, state, highest result sequence, artifact references | Each task and intent sequence identifies a unique project run. Allow at most one active run per task. Templates and drafts also use runs but require no project claim. |
| `sessions` | Local session ID, task GUID, project, physical workspace, consumer instance, permission boundary, external session reference, active status | One binding can span multiple runs. An external session on the same instance cannot be bound to different tasks simultaneously. Archive the binding when identity or permission boundaries change. |
| `workspace_claims` | Global physical workspace ID, owning account and run, canonical root directory, acquisition time, state, reconciliation evidence | Enforce exclusive writes across accounts and directory aliases. Check for overlapping parent and child directories in the write transaction. A timeout alone cannot release a claim. |

**Run completion and review.** Queued, starting, running, canceling, and unknown-outcome runs all count as active. If a writer returns a result before its exit is verified, retain the claim. Close the run and release the workspace after confirming exit and inspecting changes. Pending review is a business state that can reference the original result. It cannot satisfy a task dependency.

**投递前取消。** 授权失效或[确认任务不再符合执行条件](../DESIGN.md#updates-cancellation-and-changing-ai-providers)时，若所有启动尝试均无投递标记，在同一事务中撤销命令和租约、关闭运行、释放工作区并将原意图标为已取消。旧投递者不能再通过 T5。任何一次已有标记都须先核实实际执行情况，确认未执行或已退出并查验改动后才可释放。重新取得资格或重复扫描不改变已取消的序号，用户明确请求重启且授权有效时登记新意图。

## 3. Atomic transactions

| Transaction | Check first | Commit together | Only after commit |
|---|---|---|---|
| T1 Receive | 通道身份、批次边界、前序位置及内容冲突 | 收件输入及首次时间、批次归属、重复或隔离记录、连续批次末尾的游标 | 提交成功才确认并唤醒处理器。缺口或未解释的冲突处停止推进。 |
| T2 Process input | 输入尚未处理，对象版本匹配，复核订阅边界及相关依赖 | 当前视图、分支、处理标志、适用的批次合并与扫描完成状态、后续命令和审计 | 唤醒策略、对账或下游处理。 |
| T3 Approve | User identity, validity, revocation status, matching preview and source revisions | First valid decision, frozen plan or authorized action, immediately eligible commands, audit record | Recheck before delivery. Child nodes wait for the parent GUID. |
| T4 Register a run | 执行资格、关联任务的待处理变化、意图、实例容量和权限 | 新运行、对应意图序号、所需工作区占用和启动命令 | 允许投递。消费者报告会话引用后再登记绑定。 |
| T5 Deliver | 当前租约及尝试号、代次、目标、期限、有效限制和待处理失效信号。启动还须复核关联任务。 | 本次投递标记和命令状态 | 调用实例。外部写入另须通过下文的单次核验，所有外部等待均在事务外。 |
| T6 Reconcile a result | 原操作、命令、来源代次、适用的尝试号或结果序号及证据 | 回执、外部映射或运行结果、下一步、输入处理标志和审计 | 仅推进仍有效的分支。旧尝试的失败不得覆盖新尝试。核实执行结束和改动后才能释放写入占用。 |
| T7 Switch configuration | Candidate validated, new work paused for the affected scope, tighter restrictions persisted separately | Activate snapshot, update instance bindings eligible for new work, record revision change | Accept work under the new revision. On failure, keep the previous active revision and all effective revocations. |

T3 and T6 specialize T2 for different input types. Each input has a single processing commit. If reconciliation triggers T4 directly, register the run in that same commit or first persist a recoverable intent for the dispatcher to claim. Keep all external calls outside transactions.

**T5 后的写入核验。** 宿主收到 [`action.check`](protocol.md#33-approvals-and-external-actions) 后另开短事务。按实际通道核对账号、实例和代次，只有当前获准写入的就绪代次可以通过。匹配原命令、当前尝试和投递标记，确认尝试仍有效且尚未作出核验决定。核对动作类型、目标、冻结参数、来源版本、授权引用和期限，检查暂停、恢复限制和待处理的失效信号。以条件更新持久化本次决定和审计后才答复。重复请求不能取得第二次放行。投递租约既不能代替核验，也不能证明原尝试未执行。

## 4. Queries, retention, and recovery

| Key query | Preferred indexes and constraints |
|---|---|
| Next batch of due work | Inbox state and sequence, outbox state, instance, due time and sequence, lease expiry. Size batches to available capacity. |
| Pre-write checks | 按对象、状态和输入类型查待处理变化。检查分支、计划、当前暂停与撤权。启动项目还须按父子关系、前置任务和反向依赖查询待核实变更。 |
| Pending and expired approvals | Approval state and expiry, branch and preview revision. Check the expected state when recording a decision. |
| Reconstruct a workflow | Correlation ID, original command ID, branch ID, action ID, and external object ID. Follow the task GUID when multiple sources converge. |
| Summarize progress and unblock work | Parent GUID, prerequisite GUID, reason for waiting, next check time. Count completed tasks using verified current relationships. |
| Prevent duplicate execution | Enforce uniqueness per task for active runs, per instance and external reference for sessions, and per GUID for creation bindings. Enforce global workspace exclusivity. |

**Runtime settings pending validation.** Evaluate [modernc.org/sqlite](https://pkg.go.dev/modernc.org/sqlite) first to reduce reliance on a C toolchain. Check the SQLite version bundled with the driver before release. Use version 3.51.3 or later as the proposed baseline for the [WAL reset fix](https://www.sqlite.org/wal.html#the_wal_reset_bug). Start by evaluating [FULL synchronization](https://www.sqlite.org/pragma.html#pragma_synchronous) to protect cursors and approval records, then measure commit overhead, write contention, free disk space, and WAL growth.

**Retention.** Minimize stored message bodies, previews, and error details. After work closes, remove bodies and temporary artifacts when appropriate, retaining IDs, recall flags, revisions, outcomes, and links needed for deduplication. Retention must cover the replay window. Never automatically purge unknown outcomes, pending approvals, or active workspace claims. Keep the evidence needed to reconcile outstanding operations even when a summary exists. Store the runtime database and backups outside the repository.

**原地迁移。** 数据库格式独立于配置与协议版本。暂停写入，制作[一致备份](https://www.sqlite.org/backup.html)，逐版迁移，核对外键、唯一性、未决记录数量及控制版本。失败时停止派发并保留原库。历史信封和回执保留原版。缺少批次证据的扫描保持待核实，以新 `scanId` 重扫。缺少写入证据的动作继续对账。无法还原订阅下界时先暂停，由用户确认新起点，历史仅预览。

**识别旧库。** 在[数据目录外的活动库记录](configuration.md#5-preflight-checks-activation-and-recovery)中保存 `databaseId`、不可复用的 `controlRevision` 和 `restorePending`。身份或版本不匹配、已有库缺少记录、恢复未完成或无法证明记录连续时，启动即进入受限恢复。仅在明确初始化新库时建立匹配的库内外记录。旧格式缺少证明时按恢复处理。

权限、暂停、撤权或恢复边界发生变化时，单写者先暂停相关派发，将新控制版本持久化到活动库记录，再在库内将同一版本与变更原子提交。两步之间发生故障时保持限制，不能用旧库覆盖外部记录来消除不一致。恢复备份前，无论版本是否相同，都须先在库外持久化 `restorePending`，再替换数据库。启动时发现记录不一致也须先设此标记，避免核对中途重启跳过剩余步骤。

**恢复旧备份。**

1. 在插件取得业务数据、采集或派发前暂停所有旧授权。保留既有暂停和撤权。旧审批、自动授权、会话权限和排队命令只供核对，重启、重载配置或迟到回执都不能重新激活它们。
2. 由用户逐项核实身份、暂停范围、订阅边界和权限。仅在新授权范围内只读核查备份后的外部效果、执行进程及工作区改动。可能存在未记录的写入时，请用户核实并阻止替代动作。工作区仅在确认从未执行或确认进程已退出且改动已核对后才能释放。
3. 逐个订阅将 `autoFrom` 推进到核对完成时的[恢复边界](configuration.md#21-subscriptions-and-runtime-controls)，无法确定边界的订阅保持暂停。将下界、已确认的限制、新授权和待核实对象的阻塞状态一起提交。核对库内外标识后再清除 `restorePending`。中断后仍走受限恢复。
4. 仅开启明确恢复的范围。恢复窗口内的消息即使迟到也只能预览，旧命令不可直接重放。需继续的操作按当前来源和新授权重新决策，沿用原业务效果标识并先核对去重。
