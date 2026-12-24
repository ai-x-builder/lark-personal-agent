# Lark Personal Agent (LPA)

**Your Lark workspace, powered by your AI agents.**

Lark Personal Agent (LPA) is a local-first, event-driven framework that connects
your Lark (Feishu) workspace with AI agents through a unified plugin architecture.

It is designed to monitor messages and tasks, apply configurable policies,
and delegate work to the right AI agent while keeping you in control.

## Features

- **Message Monitoring** — Subscribe to direct messages and group conversations.
- **Smart Replies** — Automatically reply, request approval, or ignore messages.
- **Task Automation** — Detect assigned tasks and route them to project-specific agents.
- **Configurable Policies** — Define how events are filtered, processed, and handled.
- **Pluggable Agents** — Integrate Codex and other AI agents through a unified protocol.
- **Human-in-the-Loop** — Review and approve actions before execution.
- **Local-First** — Run on your own machine with local configuration and state.

## Architecture

    Lark (Feishu)
          │
       lark-cli
          │
    Source Plugins
          │
       LPA Core
    ┌─────┴─────┐
    │  Policies │
    │  Routing  │
    │  Queue    │
    │  State    │
    └─────┬─────┘
          │
    Consumer Plugins
          │
    Codex · Other AI Agents · Custom Handlers
          │
    Approval & Action Plugins

## Design Principles

- Everything is a plugin.
- Events follow a unified protocol.
- AI agents are interchangeable consumers.
- Policies govern execution.
- Humans retain control.

## Project Status

🚧 Early development. The architecture and plugin interfaces are under active design.

## License

[MIT](LICENSE)
