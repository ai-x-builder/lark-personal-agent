# LPA interaction design and business rules

[Project overview](README.md) · [Product principles](PRODUCT_SENSE.md) · [Architecture](ARCHITECTURE.md) · [Roadmap](ROADMAP.md)

**v0.1 design draft. Implementation has not started.** This document defines user-facing behavior, business rules, and acceptance criteria. See the [message protocol](docs/protocol.md) for fields, the [data model](docs/data-model.md) for stored relationships, and [configuration](docs/configuration.md) for permissions and controls.

## 1. User interactions and domain boundaries

**Replying and creating tasks are independent decisions.** You can send an automatic “Got it” and edit the task plan later, or simply link the message to an existing task in Lark (Feishu). **Only verified Lark tasks can trigger work in a local project.** The same check applies when a colleague assigns a task directly to you.

| Concept | Who manages it | What you can see or decide |
|---|---|---|
| Subscription and original message | You select the account and direct or group chat. Lark supplies the message and its version. | Which chats LPA may read, which messages match a rule, and when to pause. |
| Branch | LPA records separate decisions for the reply and task branches of the same message. | Each branch has its own rationale, draft, deadline, approval, and outcome. Rejecting one leaves the other intact. |
| Plan and task tree | LPA holds the draft plan. Lark stores tasks, task lists, parent and subtask relationships, assignees, and completion status. | Edit the plan before creation and verify each node against Lark afterward. |
| Approval and action | You approve a specific scope. The core checks authorization and records a receipt for each action. | Who will receive what, where changes will be made, which actions succeeded, and which still need verification. |
| Project and run | You register a workspace and a consumer instance. LPA tracks dependencies, inputs, progress, and results for each run. | Which project owns the task, what it is waiting for, and whether you need to provide details or review the result. |
| Session | The consumer maintains the working context. LPA binds the task to its session. | Rework can resume the same session. Different tasks have independent sessions. |

Use the local management interface to pause subscriptions, assign projects manually, add requirements, request rework, or cancel work. The interface verifies your identity. The core checks the target and its current version before proceeding. Words like “approve” or “cancel” in ordinary chat carry no administrative authority. The approval plugin can respond only to registered approval requests.

## 2. Plugin responsibilities

Each plugin has one role. **You set the limits. The core decides what happens next.** Sources collect subscribed data. The core verifies the account and scope, combines policy recommendations, and checks routing candidates. Consumers produce content or project results, approval plugins record your decisions, and action plugins report external outcomes. The core can ask a source to verify an outcome.

The table shows inputs and outputs from the perspective of the six plugin roles. The core sends each command to a specific instance. All events and results return to the core. A plugin can have multiple instances, each bound to one account scope.

| Plugin ID | Input | Output | Responsibilities and limits |
|---|---|---|---|
| `source.lark-im` | Chat subscription, cursor, `im.refresh` | `im.received`, `im.edited`, `im.recalled`, `im.snapshot` | Extracts the chat, sender, message body, mentions, and reply relationships. Filters out your own messages and never sends automatic replies. |
| `source.lark-task` | Startup scan, change notifications, `task.refresh` | `task.changed`, `task.snapshot`, `task.scan-finished` | Verifies task details, your assignment, and subtask relationships. Cannot dispatch work directly from a notification. |
| `policy.message-rules` | `policy.evaluate` with the message and subscription rules | `policy.decided` | Makes separate recommendations about replying and creating or linking a task. Can specify a capability but cannot select an AI account. |
| `policy.task-rules` | `policy.evaluate` with the verified task and dependency status | `policy.decided` | Recommends summarizing progress, waiting, executing, or stopping. Cannot relax the core’s dispatch criteria. |
| `router.bindings` | `route.resolve` | `route.resolved` | Recommends a handler based on capabilities, task list, project, and available plugins. Cannot open a workspace or start a session. |
| `consumer.template` | `work.start` with `reply.compose` | `work.finished` | Renders a fixed draft from approved template variables. Requires no AI or project access. |
| `consumer.assistant` | `work.start` with `reply.compose` or `task.plan` | Progress updates and `work.finished` | Optional conversational AI that drafts replies or proposes a task breakdown. Cannot send messages, create tasks, or read project files. |
| `consumer.codex` | `work.start` with `project.execute`, optionally `work.inspect` and `work.cancel` | Progress updates, `work.finished`, and a session reference. Inspection and cancellation return `work.status`. | Works only in the approved project with the granted permissions. Cannot write back using your Lark identity, switch projects on its own, or mark tasks complete. |
| `approval.local` | `approval.request`, `approval.invalidate` | `approval.decided` | Shows a local preview and collects your decision only for an existing request. |
| `action.lark-im` | `action.execute`, `action.inspect` | `action.receipt` | Sends the approved text in reply to the specified message and reports the outcome. Cannot change the recipient or edit the text. |
| `action.lark-task` | `action.execute`, `action.inspect` | `action.receipt` | Creates parent tasks and subtasks in Lark one node at a time. Reporting progress and marking tasks complete require separate authorization. Cannot dispatch work to consumers. |

Read and write plugins may share a Lark adapter. Each gets only its approved capabilities. Plugins cannot expand their permissions, report results for other instances, modify shared state directly, or dispatch work to each other.

Disabling the sending plugin leaves the task branch available. Ignoring a message, entering content manually, and executing a fully specified, authorized action require no consumer. Templates, manual approval, sync, and progress tracking remain available with AI disabled.

## 3. Subscriptions and message handling

### Which messages LPA reads

- **First subscription.** Select a direct or group chat by ID and type. For direct chats, you can also verify the contact. LPA reads incrementally from activation onward, excluding your own messages and unsubscribed chats. The first release focuses on text and references to original messages. “@me” requires an explicit mention. Support for edits, recalls, and threads still needs verification in the target tenant.
- **Unexpected disconnect.** LPA resumes from the last confirmed position and deduplicates by account, chat, original message, and processing goal. Sending the same text again creates a new message. LPA flags gaps it cannot fill for verification.
- **手动暂停。** 暂停采集和新派发，保留已有待办，继续接收在途回执。恢复时展示暂停区间，默认只预览漏收消息。可选择个别消息重新处理，或跳过整个区间。手动重处理仍须核对当前授权并去重。
- **跳过后的回读。** 即使重叠轮询、迟到通知或重启后首次读到被跳过的消息，也不能据此新建自动分支。无法判定原消息属于哪个时段时只供预览。已知消息的编辑和撤回仍须使旧草稿、审批和未执行动作失效。暂停前的待办须重新核实来源后才能继续。详见[订阅恢复边界](docs/configuration.md#21-subscriptions-and-runtime-controls)。

### How the core decides each branch

1. **Check scope.** The core checks the subscription, sender, duplicates, recalls, and pause status. Message content, model output, and plugin declarations cannot grant permissions.
2. **Select rules.** Match replies and task creation separately. Skip rules that abstain and use the highest numeric priority among the remaining matches. If every rule abstains or none match, record only the essential reason and skip the model call. If a required policy plugin fails, pause the affected branch.
3. **Resolve conflicts.** At equal priority, ignore takes precedence over approval, followed by automatic execution. Ignoring ends the branch. If the remaining rules disagree on the target, template, or project, you choose.
4. **Verify permissions.** Automatic execution requires prior authorization covering the action. By default, LPA disables automatic sending of AI drafts, task creation without approval, project writes, and automatic task completion. Permission to send a fixed template never extends to AI drafts.

### Routing and approval

| Need | Selection order | If there is no single usable match |
|---|---|---|
| Fixed reply, AI draft, or task breakdown | Verify the capability, then select a consumer instance based on the chat, permitted data scope, and destination. | Allow manual entry. Never forward a private chat to another model automatically. |
| Project for a task | Your manual assignment → task list GUID → title rule → parent task’s project if inheritance is explicitly enabled. | Leave the task unassigned if equal-priority rules point to different projects, nothing matches, or the directory is invalid. Never guess a directory. |
| Project execution | Verify the latest task, workspace, authorization, instance capabilities, and session ownership. | If the executor is unavailable, pause and retain the session and artifacts. |
| External actions and approval | Select the configured action instance and your approval channel by account and operation type. | Keep the request pending if a handler is missing. Never approve it automatically. |

The approval preview shows the original request, full content, target, scope, and expiry. You can approve, reject, or edit. Edits require a new preview and expired requests must be renewed. Approval covers only that version and scope. Before writing, the core rechecks the original content, target, and current permissions for both automatic and manually approved actions. If verification fails, the action pauses.

**Direct message example.** A contact sends `M80`. Your rule requires approval before sending. You see the sender’s identity, original message, draft, and expiry. Editing the draft invalidates the old preview. If you approve the same version through two channels at once, only the first valid decision triggers a send. If the sender recalls the message before dispatch, LPA invalidates the pending action and ignores late approval. Editing the original also invalidates the old draft. LPA never automatically resends or retracts a reply it already sent.

## 4. Task execution and sessions

### From a plan to Lark records

Linking an existing task locally requires no Lark write. When you create a task tree or add subtasks, the preview lists each node’s title, description, task list, assignee, due date, parent, and prerequisites. The core checks for unique nodes, valid parents, and dependency cycles. It verifies your write access and whether the content is suitable for everyone who can see the target task list. Approval freezes that version. Adding nodes requires separate authorization.

Before creation, the core assigns each node a stable action ID. It uses Lark’s idempotency features where supported and includes a non-sensitive source marker that can be read back when possible. It obtains the parent task’s Lark GUID before creating subtasks under it. An existing parent must be verified first.

If someone edits or recalls the original message, LPA stops pending writes for that version and keeps tasks already created. Before dropping missing nodes, reconfirm the remaining scope and dependencies. Sending a task link to the original chat and posting progress to Lark each require their own authorization.

### Which tasks qualify for dispatch

1. **Verify the current assignment.** Startup and periodic scans cover incomplete tasks assigned to you. The first scan previews the scope. LPA reconciles change notifications, creation receipts, and scans by account and task GUID. Tasks you only follow, have already completed, or no longer own are ineligible. LPA continues checking tracked tasks for completion, deletion, or reassignment. Absence from a scan cannot establish completion.
2. **Check hierarchy and dependencies separately.** Parent tasks only summarize progress. A node qualifies only after LPA verifies the tree, confirms the node has no subtasks, and checks that all prerequisites are complete in Lark. Hierarchy alone sets no order. Your to-do list may omit subtasks. If any are hidden or the list is incomplete, LPA flags the relationship for verification.
3. **Authorize the project.** LPA selects the project using the routing rules above and displays the workspace, task requirements, and required permissions. Project access needs approval. Writes require separate authorization. If you decline writes, you can choose read-only analysis. The core rechecks eligibility immediately before starting.
4. **Track progress separately.** For example, “1/3 complete in Lark · 1 running · 1 pending review.” The total counts actual subtasks in Lark. Reassignment stops your work and preserves the parent relationship. Consumer results remain pending review. Only confirmed completion in Lark clears a dependency.

### Updates, cancellation, and changing AI providers

**运行与会话。** 一次运行（`runId`）对应一轮工作，同一任务的多轮工作可以沿用会话（`sessionRef`）。首次符合条件、需求实质变化、任务重开、用户补充要求或请求返工时，对账可登记新的执行意图。重复扫描和进度评论不触发新运行。每个任务最多有一个活动运行，结果注明实际使用的需求版本。

**快速编辑。** 只按可核实的顺序评估实际取得的版本。若依次读到 A → B → A，保留三次修订，运行期间只保留最新待处理需求。若仅收到变更通知且无法核实中间版本，提示历史可能缺失。回查仍为 A 时不推断 B，也不因通知数量新增运行。回查得到 C 时只评估一次 A → C。无法确定先后时重新读取当前详情，迟到的旧版本不得覆盖新状态。

**执行资格变化。** 对账同时检查任务本身、子任务和前置任务。即使当前任务的版本未变，相关任务变化也须触发复核。

| 核实结果 | 当前运行和后续操作 |
|---|---|
| 任务完成、转派、删除，叶子任务新增子任务，或仍需满足的前置任务重开、确认删除 | 停止新派发。确认从未投递时[原子取消](docs/data-model.md#25-consumer-runs-and-sessions)。可能已投递且尚未确认结束时请求停止并核查原运行。保留改动和迟到结果供核对，不推进已失效的工作。删除前置任务不算完成依赖。 |
| 子任务列表不完整、前置任务不可见或状态查询暂时失败 | 标为待核实，冻结新派发及结果引发的后续动作，重新查询。保留原运行记录和工作区，不凭缺失数据判定完成或取消。 |
| 恢复资格 | 重新核对最新任务、依赖、路由和授权。未登记运行的有效意图仍可处理。已取消的意图不能复活，重新启动须有新意图及有效授权。 |

无法取消时显示“等待执行停止”，无法查询状态时请用户核实。即使资格很快恢复，也须确认旧执行已经结束并检查改动，才可释放其写入占用或开始下一轮。

- **Switching the drafting AI.** The new instance declares `reply.compose`, the fields it needs, and its data destination. Once it passes protocol checks and receives separate authorization, change the binding for that chat. Keep the same message source, approval process, and sending plugin.
- **Resuming project work.** The account, task GUID, project, physical directory, consumer instance, and permission scope must all match. When switching instances or if resumption is unavailable, first verify that the previous run has stopped. Review the summary, transferable artifacts, and new permissions before opening a new session. The new instance inherits no credentials, full chat history, or write permissions from the previous one.

## 5. From one group message to two sessions

> Client Team · Lin mentions you. “The login screen sometimes goes blank. Please investigate and add a regression test.”

All IDs in this example are fictional. You (`U1`) subscribe to group `G8`. Lin (`U2`) sends message `M42`. Its first version triggers event `E01`. After verifying the author and subscription, the core records two branches under correlation ID `C01`. Follow the same message through the [protocol trace](docs/protocol.md#5-group-message-trace) and [local records](docs/data-model.md#1-tracing-a-message-to-a-result).

- **Reply `B1`** uses the preauthorized template “Got it. I’ll take a look.” Action `A1` replies to the original message. Lark returns `M43`. The source ignores this outgoing reply when it sees it again.
- **Task creation `B2`.** A conversational AI with permission to read this message drafts plan `P7`. You can also fill it in yourself. Through approval `H7`, you authorize the three writes in version 1. You can approve task creation even if the reply fails. Rejecting the plan leaves any sent reply intact and creates no tasks or project sessions.

All three nodes belong to the “iOS Client” task list and are assigned to you. Prerequisites govern when project work can start. Both subtasks can be created in Lark immediately.

| Node | Lark title | Parent | Prerequisite | Action ID | Lark receipt |
|---|---|---|---|---|---|
| `N0` | Resolve the blank login screen | None | You approved the plan | `A2` | Parent task `T100` |
| `N1` | Diagnose and fix the blank screen | `N0` | None | `A3` | Subtask `T101` |
| `N2` | Add a regression test | `N0` | `T101` is complete in Lark | `A4` | Subtask `T102` |

If the change notification for `T100` arrives before the receipt for `A2`, LPA links the node using a verifiable source marker or receipt. A title match alone is insufficient. If `A4` times out, LPA retains the first two nodes and shows “2 verified, 1 pending verification.” Dispatch waits until LPA verifies all relationships in the batch. See [recovery and observability](ARCHITECTURE.md#5-recovery-and-observability).

| Milestone | Progress and next steps |
|---|---|
| Task tree created | Lark shows 0/2 complete. `T100` summarizes progress and `T102` waits. The task list GUID maps `T101` to the Mobile project and `codex-mobile`. After separate approval for writes, run `R1` starts session `S1`. |
| Fix pending review | Lark still shows 0/2. If you request rework, LPA rechecks permissions and run `R2` resumes `S1`. |
| Fix complete | You mark `T101` complete in Lark, or approve a separate completion action that LPA verifies by reading the task back. Lark shows 1/2 complete. `T102` starts its own session `S2` with an approved summary of the fix. |
| Regression test complete | Lark shows 2/2 complete. LPA prompts you to review the parent task. Completing the parent task and sending a summary to the original group require separate approvals. |

## 6. Acceptance criteria

以下验收项均未执行。[契约测试](tests/contracts/)使用虚构数据，[跨插件场景](tests/scenarios/)默认隔离真实账号和项目。每项检查同时核对可见结果、持久化状态、命令与投递记录、外部调用次数、工作区占用及审计原因。涉及重启时，用同一临时数据库重新打开验证。

| ID | 场景或注入的故障 | 预期结果 |
|---|---|---|
| C01 | 插件 ID 冲突、主版本不兼容，或插件请求越权。 | 相关实例不能就绪。说明原因，其他实例继续运行。 |
| C02 | 消费者伪造发送命令、用户审批或其他实例的回执。 | 核心拒绝并记录该请求，外部写入为零。 |
| C03 | 同一 ID 在确认丢失后重投，再用同一 ID 改正文。不同租户的同名账号也使用该 ID。 | 同内容重投沿用首次 `receivedAt` 和原确认，只处理一次。改正文时隔离冲突并保留原件。不同租户按账号范围独立处理。 |
| C04 | 进度乱序、最终结果重复，或执行停止后收到旧结果。 | 进度不回退，最终结果只计一次，迟到结果不触发后续动作。 |
| C05 | 禁用对话 AI 或更换消费者。 | 模板、人工处理和同步仍可用，新实例不继承原有权限。 |
| C06 | 动作插件缺少 `action.check`，或核验时账号、尝试、目标或参数错配。再测试重复请求和换代后才发来的原通道请求。 | 缺少核验能力时禁用写入。错配、重复及旧代请求均拒绝并留痕。内置和外部插件对合法尝试各只能取得一次放行。 |
| C07 | 未知或确认失败的回执缺少外部 ID 和完成时间，成功回执缺少证据。另测第一次尝试的失败回执在第二次获准后才到达。 | 前两类回执可记录，缺证据不得认定成功。未知结果阻止替代写入。旧失败不关闭第二次尝试，不触发第三次写入。 |
| S01 | 首次订阅后断线，恢复时收到跨页重复消息和自己的回复。 | 历史消息不触发自动发送。每条新消息只处理一次，不产生回复循环。 |
| S02 | 拒绝回复并批准建任务，再测试相反的决定。 | 两条分支相互独立，各自获准的外部效果最多发生一次。 |
| S03 | 审批过期、原消息变化，或撤回先于原消息到达。 | 旧决定失效，迟到的原消息不能恢复已撤回的内容。 |
| S04 | 父任务通知先于回执到达，刚创建第三个节点时宿主崩溃。 | 恢复后只有一个父任务和两个子任务，父任务没有执行会话，派发遵守依赖顺序。 |
| S05 | 用户仅关注任务、已完成自己的部分、看不到全部子任务，或扫描中断。 | 不误派发，保留已知状态并说明仍需核实的事项。 |
| S06 | 两个任务属于同一清单。用户要求其中一个返工，另一个被转派。 | 原会话相互独立。返工续接正确会话，转派任务停止执行。 |
| S07 | 多个清单指向不同项目，或项目目录无效。 | 任务等待分配，不在当前目录启动执行器。 |
| S08 | 飞书发送成功但回执丢失，首次查询返回未知，之后查到成功并收到迟到回执。另测执行器取消超时。 | 两种情况均先核查，未知期间暂停相关操作。消息只发送一次、成功只入账一次。取消超时不释放写入占用，不产生并发写入。 |
| S09 | 预览新策略或回放历史输入。 | 展示规则匹配原因。外部写入、模型调用和项目启动次数均为零。 |
| S10 | 撤回已入库，消息视图尚未更新，回复命令即将投递。 | 投递检查发现未处理的撤回，暂停投递并使旧动作失效，发送次数为零。 |
| S11 | 项目运行已占用工作区，启动命令投递前授权过期。 | 若所有尝试均未开始投递，在同一事务中取消运行、撤销命令并释放工作区。原派发者不能继续。 |
| S12 | 两个项目通过不同别名指向同一目录，首个运行取消超时。 | 第二个写入者等待。即使投递租约过期，在原执行结束且改动核实前也不得释放工作区。 |
| S13 | 扫描两批 `[A,B]`、`[B,C]`。末批仍在收件箱时先处理结束记录，随后重启、重放。另测空扫描、缺批和同批冲突。 | 末批合并前不比较。全部合并后仅比较一次，原始 4 条、成员 3 项。合法空扫描可完成，缺批或冲突不能完成或误报任务消失。 |
| S14 | 收紧数据外发权限并切换消费者，新实例握手失败。 | 无关订阅继续运行，旧快照不能恢复已撤销的权限，新实例收不到业务内容。 |
| S15 | 插件重启后收到旧代确认外部成功的回执。另测旧执行器仍在排空时任务被转派，随后原通道断开。 | 核实并记录原动作效果，旧代不能领取新命令或推进已取消分支。宿主只向原通道定向发送原运行的查询和取消命令。断线不改投新代，状态未核实前保留工作区。 |
| S16 | 收件时磁盘写入失败。恢复后再次收到同一批数据。 | 失败时不确认批次、不推进游标。恢复后完整接收该批次，仅为新记录写入首次收件时间，不重复派发已有记录。 |
| S17 | 暂停期间有新消息，恢复时选择跳过。重启后经重叠轮询首次读到它，还有边界不明的消息、旧待办的撤回和一条真正的新消息。 | 跳过和边界不明的消息均不调用模型、不回复、不建任务。旧待办因撤回失效。新消息按规则处理一次。 |
| S18 | T5 后、插件核验前撤权，或核验超时。另测放行后已经发出请求再撤权、回执丢失。 | 前两种情况下本次外部写入为零。已发出的请求按原 `actionId` 对账，未知期间无补发，已生效的结果只记一次。 |
| S19 | 叶子任务新增子任务，或其前置任务重开、确认删除。分别在投递前、运行中触发，再模拟取消超时、资格恢复和暂时不可见。 | 未投递时原子取消。执行中请求停止，退出及改动核实前无第二次启动。失效结果仅留作证据，资格恢复不复活旧意图。暂时不可见时保留现场并回查。 |
| S20 | 运行中依次核实 A → B → A，再重放旧版 B。另测只收到两次通知，回查为 A 或 C。 | 第一组保留三次修订，待处理需求只留最后一版。第二组提示历史可能缺失，回查为 A 不新增意图，变为 C 只更新一次。原运行结束前均不新增启动。 |
| S21 | 备份后撤销私聊外发授权并暂停订阅，恢复旧库，核对中再次重启。随后明确解除暂停、仅恢复读取权限，收到迟到的历史消息和新消息。 | 旧审批和排队命令保持失效。重新确认前不采集、不外发、不启动项目。重新授权后历史消息只预览，旧队列和新消息的模型调用及外发次数均为零，未决写入仍须对账。 |
