# Lark Personal Agent (LPA)

**Your Lark workspace, powered by your AI agents.**

LPA is a personal assistant framework for Lark (Feishu) that runs independently on your computer. It monitors the direct messages, group chats, and tasks you select. Your rules determine when to reply, when to ask for approval, and which local project and AI session should handle each task.

> **Design stage.** The core technology choices are confirmed. This repository contains design documents and a directory scaffold. There is no installable or runnable release yet.

## Two ways to start work

- **From a conversation.** A teammate asks you in a group chat to fix a bug and add a test. You can automatically reply “Got it” and decide separately whether to create a parent task and two subtasks in Lark.
- **From a Lark task.** A teammate assigns a task directly to you. LPA checks the assignee and completion status, uses rules such as task list mappings to select a local project, and gives each actionable task its own session.

Lark manages the task hierarchy and completion status. LPA tracks dependencies, execution progress, and pending approvals. Codex is one of several possible consumers. Rules, templates, and manual workflows remain available with AI disabled.

## Where to start

| What you want to know | Guide |
|---|---|
| Who LPA serves, which problems it solves, and how to prioritize features | [Product principles](PRODUCT_SENSE.md) |
| How a message becomes a task, who can approve actions, and what each plugin does | [Interaction and domain design](DESIGN.md) |
| How the Go core dispatches events, manages plugins, and recovers from interruptions | [Architecture and technology decisions](ARCHITECTURE.md) |
| Current progress, proposed delivery sequence, and completion criteria | [Product roadmap](ROADMAP.md) |

## Technical references

| Topic | Reference |
|---|---|
| Envelope fields, message types, action receipts, and a message-by-message trace | [Unified message protocol](docs/protocol.md) |
| SQLite relationships, uniqueness constraints, transactions, and recovery | [Data model](docs/data-model.md) |
| Plugin manifests, subscriptions, routing, permissions, and configuration changes | [Configuration](docs/configuration.md) |

For a first review, follow [one group message through two sessions](DESIGN.md#5-from-one-group-message-to-two-sessions), then check the [acceptance criteria](DESIGN.md#6-acceptance-criteria). The roadmap tracks design and validation status.

## License

[MIT](LICENSE)
