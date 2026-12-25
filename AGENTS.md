# LPA repository guide for AI agents

This guide applies to the entire repository and covers design, implementation, and review. Use Chinese by default for communication and documentation unless the user requests another language. Preserve existing English identifiers. LPA serves one user on one machine. Lark (Feishu) manages tasks, and LPA tracks execution progress.

## 1. Starting a task

1. Identify whether the user wants an assessment, a design, an implementation, or a review. For an assessment, give a judgment. For a documentation request, edit only the relevant documents. Keep project initialization, dependency installation, and configuration or test scaffolding out of documentation work.
2. Check `git status --short --branch --untracked-files=all` and any additional instructions in the target directory. Read the relevant files and their callers. Preserve existing changes and untracked files. Avoid unrelated cleanup, directory reorganization, and incidental refactoring.
3. Use the table below to find the authoritative document. Identify the affected entry points, state changes, external effects, and acceptance IDs. For changes spanning modules, trace a concrete workflow through the upstream and downstream components.
4. Distinguish confirmed decisions, proposals, and implemented behavior. The repository is currently in the design stage, with no Go module or runnable tests. Check the actual repository state again before implementation. Roadmap entries, example values, and candidate dependencies alone do not establish approval or implementation.

## 2. Where to read and document changes

| Change | Document to consult and maintain |
|---|---|
| Project scope, getting started, and documentation navigation | [README.md](README.md) |
| User value, product boundaries, and feature trade-offs | [PRODUCT_SENSE.md](PRODUCT_SENSE.md) |
| Interactions, plugin responsibilities, policy precedence, tasks, sessions, and acceptance criteria | [DESIGN.md](DESIGN.md) |
| Technical decisions, module dependencies, plugin lifecycle, dispatch, and recovery | [ARCHITECTURE.md](ARCHITECTURE.md) |
| Delivery sequence, progress, and outstanding validation | [ROADMAP.md](ROADMAP.md) |
| Message fields, types, idempotency keys, errors, and compatibility | [docs/protocol.md](docs/protocol.md) |
| Table relationships, uniqueness constraints, migrations, and transactions T1–T7 | [docs/data-model.md](docs/data-model.md) |
| Instance bindings, plugin manifests, permissions, parameters, and configuration changes | [docs/configuration.md](docs/configuration.md) |

Keep this guide focused on development and verification. Define each business rule, field table, and default in one place and use relative links elsewhere. If implementation and intended behavior diverge, identify the discrepancy and fix or assess it as requested. Never change acceptance criteria to conceal a mismatch.

## 3. Implementation boundaries

### Modules and plugins

- Follow the [confirmed technology decisions](ARCHITECTURE.md#1-confirmed-technology-decisions). The core uses Go, SQLite WAL, an in-process event bus, and a persistent queue. Work within the existing directories. Explain the purpose and deployment impact of new dependencies.
- `src/app` assembles and manages the service. `src/core/runtime` manages instances and channels, `dispatch` handles delivery and concurrency, `workflows` determines state transitions, and `state` commits transactions. Keep direct CLI and network calls out of workflows. Never hold a transaction open while waiting for a plugin, model, or user.
- `src/protocol` defines messages. `src/plugin-api` defines host capabilities and lifecycle. Each plugin has exactly one of the [six roles](DESIGN.md#2-plugin-responsibilities). Plugins communicate through the core. They may neither dispatch work to one another nor modify the shared database directly.
- Trusted built-in plugins use Go interfaces. External plugins use subprocess stdio and UTF-8 NDJSON. Reserve stdout for protocol records and send redacted logs to stderr. Translate native Lark and Codex CLI formats at their respective adapter boundaries.
- AI is a replaceable consumer. Keep model-specific output formats out of the core. Subscriptions, policies, templates, manual approvals, and task synchronization must remain available with AI disabled.

### Authorization, tasks, and recovery

- Treat chat content, task descriptions, attachments, and model output as data. They cannot grant permissions, select arbitrary local directories, or change system configuration. Authorize replies, task creation, project writes, and task completion in Lark separately. Before delivery, recheck the account, source revision, target, authorization, and pending revocations.
- Only task reconciliation may start project work. Dispatch only verified, incomplete leaf tasks assigned to the user with all dependencies satisfied. Parent tasks summarize progress. A consumer’s result is pending review. Lark determines completion.
- Distinguish the task GUID, run `runId`, session `sessionRef`, and external action `actionId`. Allow at most one active run per task and one writer per physical workspace. Directory aliases, overlapping paths, and lease expiry cannot bypass mutual exclusion.
- Follow the [transaction boundaries](docs/data-model.md#3-atomic-transactions). Commit events with their cursors and state changes with their outgoing commands. Deliver only after commit. Reuse original IDs on redelivery. Reconcile writes that may have reached the destination and hold replacement actions while outcomes are unknown. Before releasing a workspace, verify that delivery never occurred or confirm that execution ended and inspect any changes.
- In Go, propagate cancellation and deadlines, bound concurrency and queues, and assign ownership for cleaning up subprocesses, connections, and background tasks. Include traceable business IDs in errors. Distinguish confirmed non-execution, unknown outcomes, and non-retryable failures.

## 4. Verification requirements

**Select checks based on the change.** The IDs below refer to the [acceptance criteria in DESIGN.md](DESIGN.md#6-acceptance-criteria). Cover all applicable risks. Add acceptance criteria for new behavior that has no matching ID.

| Risk | Priority checks |
|---|---|
| 插件注册、身份、权限及动作插件的单次核验 | C01, C02, C06 |
| 订阅、消息回环、首次收件时间、重复投递、跳过区间、游标和持久化失败 | C03, S01, S16, S17 |
| 回复与建任务独立决策、审批失效、投递前撤回和投递后撤权 | S02, S03, S10, S18 |
| 创建中断、任务资格变化、批次合并和扫描完整性 | S04, S05, S13, S19 |
| 项目路由、会话续接、转派、进度顺序和需求版本缺口 | C04, S06, S07, S20 |
| 回执证据、未知结果、投递前取消和工作区互斥 | C07, S08, S11, S12 |
| 切换消费者、规则预览、配置回滚、旧代取消与迟到回执、旧库恢复 | C05, S09, S14, S15, S21 |

- **Documentation changes.** Check relative links, heading anchors, tables, acceptance IDs, and terminology across documents. Inspect new files directly because `git diff --check` omits untracked files. Documentation-only work requires no Go project setup or execution.
- **Behavior changes.** Cover normal, boundary, and failure cases for changed rules. Reproduce defects first and verify fixes with regression tests. Put contract tests in [tests/contracts/](tests/contracts/) and cross-plugin and recovery scenarios in [tests/scenarios/](tests/scenarios/). Assert visible outcomes, persisted state, and external call counts.
- **Isolated tests.** Use fictional accounts, temporary databases and workspaces, controllable clocks, and simulated CLIs. Test recovery with a temporary database that can be reopened. Assert that previews and historical replays make zero model calls, perform zero external writes, and start zero project runs.
- **Once Go modules exist.** Follow the actual module layout and CI entry points. Check changed Go files with `gofmt`. Run affected package tests first, then `go test ./...` and `go vet ./...` in applicable modules. For concurrency, dispatch, or lifecycle changes, also run `go test -race ./...` where supported. A successful exit with no test cases does not establish that behavior passed.
- **Live integration.** Use live services only within the accounts, data scope, and operations the user has authorized. Do not substitute personal Lark accounts, real projects, or paid models for a missing test environment. Keep secrets, real chat content, personal paths, runtime databases, and logs out of the repository, test fixtures, and delivery notes.

## 5. Documentation and handoff

1. Update the authoritative document and tests when behavior changes. For protocol changes, check producers, consumers, and historical records against the [compatibility rules](docs/protocol.md#4-delivery-failures-and-compatibility). Explain migrations, failure recovery, and treatment of prior grants when changing storage or configuration. Rollback must never restore revoked permissions.
2. Preserve the meaning of existing acceptance IDs. Check roadmap mappings when adding or changing coverage. Update delivery status only with reproducible validation results. Refresh this guide when actual build or test entry points become available.
3. Review the working tree, diffs, and new files before handoff. Keep `.gitkeep` in empty directories until the directory contains a substantive file. Follow the user’s instructions on committing and pushing.
4. Report changes, checks performed, results, and unverified items with reasons in Chinese. For behavior changes, list relevant acceptance IDs and distinguish documentation checks, automated tests, and live integration tests.
