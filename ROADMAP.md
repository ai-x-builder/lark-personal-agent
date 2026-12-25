# LPA product roadmap

[Project overview](README.md) · [Product principles](PRODUCT_SENSE.md) · [Acceptance criteria](DESIGN.md#6-acceptance-criteria)

**Current stage · Design.** There is no runnable application yet. None of the acceptance checks below have been run.

## 1. Current status

| Status | Scope |
|---|---|
| Confirmed | One user on one machine, Lark (Feishu) as the authority for task hierarchy and completion, AI as a replaceable downstream consumer, and the [initial technology decisions](ARCHITECTURE.md#1-confirmed-technology-decisions) |
| Designed, pending validation | Plugin interactions, protocol 1.0, the logical database model, recovery, and configuration. Driver versions, file formats, and runtime settings remain proposals. |
| Not started | Implementation, automated tests, live integration with a Lark tenant and an executor, performance measurements, installation, and distribution |

## 2. Proposed delivery sequence

各阶段按依赖关系推进，尚未承诺日期或版本。每个阶段都要回归此前通过的检查。下表标明首次验收和需要重点复查的场景。S08 的消息发送和执行取消分别在第 2、3 阶段首次验证，第 4 阶段完整回归。具体断言见[验收标准](DESIGN.md#6-acceptance-criteria)。

| 阶段 | 用户可以做什么 | 建议的完成条件 | 验收编号 |
|---|---|---|---|
| 1 · 本地核心 | 查看模拟事件的处理过程，停机后继续处理。 | 在无真实账号和模型的环境验证实例注册、首次收件时间、重复与冲突输入、持久化投递和写入失败恢复。 | C01–C03、S16 |
| 2 · 消息处理 | 订阅私聊和群聊，选择自动回复、审批或忽略，暂停后可预览或跳过。 | 旧消息、已跳过的消息、本人消息、编辑、撤回和过期审批不造成误发。验证写入前核验、投递后撤权、丢失回执和未知结果对账。 | C06–C07、S01、S03、S08（发送）、S10、S17–S18 |
| 3 · 任务执行 | 将分配给自己的任务交给正确项目中的独立会话，查看待审核结果。 | 验证跨页重复和中断恢复、路由与会话续接、需求版本缺口、转派和运行中资格变化。取消超时仍保持工作区互斥。 | C04、S05–S07、S08（取消）、S11–S13、S15（旧代取消）、S19–S20 |
| 4 · 消息建任务 | 从聊天建立飞书任务树，按依赖跟进进度。 | 回复和建任务独立审批。中断后只补缺失节点，回归两类未知结果及依赖重开，确保不重复创建或执行。 | S02、S04、S08、S19 |
| 5 · 扩展与管理 | 切换消费者，预览规则，撤权并回滚配置。 | 新旧实例权限隔离，旧代只核对已有工作。切换失败不恢复已撤销权限，停用 AI 后模板、人工处理和同步仍可用。 | C05、S09、S14–S15、S18 |
| 6 · 发布准备 | 在目标机器安装、升级、诊断和恢复。 | 全量回归，验证后台启动、备份恢复、持续运行和依赖缺失时的降级。旧库恢复及二次中断不能恢复旧授权。通过后再发布安装说明。 | S21、全部 C 和 S 项 |

## 3. Before relying on a live environment

| 待验证问题 | 所需证据 |
|---|---|
| 目标账号能看见哪些私聊、群聊、话题和任务变化？ | 记录读取权限、延迟、编辑和撤回的可见性、原消息创建顺序、可取得的任务版本、分页及父子关系完整性。标出无法核实的时段和关系。 |
| 外部写入超时后，能否核实结果？ | 在隔离环境重现核验前后撤权、回执丢失和通知先到。验证适配器能禁止自行重试，记录每类动作的成功证据及需要用户核对的情况。 |
| 执行器中断或换代后，能否查明旧任务是否仍在运行？ | 验证会话续接、原通道定向取消、已有改动检查，以及通道断开或无法查询时的工作区保护。 |
| 备份恢复能否保留用户对权限的选择？ | 在隔离环境恢复撤权前的旧库，分别在替换数据库后及完成核对前中断。验证重启后仍受限，重授权时仍能识别迟到的历史消息。 |
| 后台服务能否承受真实负载？ | 测量启动依赖、空闲资源占用、采集延迟、排队耗时、写锁等待及未决操作。依据[架构复评条件](ARCHITECTURE.md#6-when-to-revisit-the-technology-choices)定位瓶颈。 |

Update progress after each stage using reproducible validation results. Design drafts, directory placeholders, and unexecuted acceptance checks do not count as delivered features.
