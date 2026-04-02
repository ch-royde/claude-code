# Claude Code Architecture — Complete Skills Package

## Description

A comprehensive 12-part skills series documenting the complete internal architecture of **Claude Code** — Anthropic's AI coding assistant CLI tool. Covers every major subsystem from the query loop to the terminal renderer.

## Trigger

Use this skill series when you need to:
- Understand how Claude Code works internally
- Navigate the ~1902-file TypeScript codebase
- Modify or extend any subsystem
- Debug issues across module boundaries
- Build similar AI agent CLI tools
- Understand multi-agent orchestration patterns
- Learn terminal UI rendering with React
- Study MCP protocol implementation
- Understand enterprise permission/settings systems

## Skills Index

| # | File | Topic | Key Content |
|---|------|-------|-------------|
| 00 | [00-overview.md](./00-overview.md) | **Project Overview** | Tech stack, module map, data flow, architectural patterns |
| 01 | [01-core-loop.md](./01-core-loop.md) | **Core Conversation Loop** | Store, AppState, query(), QueryEngine, ToolUseContext, streaming |
| 02 | [02-tool-system.md](./02-tool-system.md) | **Tool System** | Tool interface, registration, 38+ tools (Agent, Bash, File*, MCP, Web, Todo) |
| 03 | [03-task-system.md](./03-task-system.md) | **Task System** | TaskType, lifecycle, LocalShell, LocalAgent, Remote, InProcess, Dream |
| 04 | [04-services.md](./04-services.md) | **Services Layer** | API client, MCP protocol, LSP, context compaction, analytics, OAuth |
| 05 | [05-cli-commands.md](./05-cli-commands.md) | **CLI & Commands** | Entrypoints, 90+ commands, structured IO, transports, SDK contract |
| 06 | [06-terminal-ui.md](./06-terminal-ui.md) | **Terminal UI** | Custom Ink engine, reconciler, Yoga layout, screens, design system |
| 07 | [07-permissions.md](./07-permissions.md) | **Permission System** | Modes, rules, classifiers, denial tracking, enterprise policy |
| 08 | [08-settings-config.md](./08-settings-config.md) | **Settings & Config** | Multi-source merge, MDM, managed settings, bootstrap state, migrations |
| 09 | [09-plugins-skills.md](./09-plugins-skills.md) | **Plugins & Skills** | Plugin loading, marketplace, skill discovery, hot-reload, hooks integration |
| 10 | [10-multi-agent.md](./10-multi-agent.md) | **Multi-Agent System** | Swarm backends, coordinator mode, teammate lifecycle, agent spawning |
| 11 | [11-infra-utils.md](./11-infra-utils.md) | **Infrastructure** | Telemetry, hooks, git ops, context building, bridge, key utilities |

## How to Use

1. **Start with 00-overview** for the big picture and module map
2. **Follow the data flow**: 05 (CLI entry) → 01 (query loop) → 02 (tools) → 04 (services)
3. **For specific domains**: Jump directly to the relevant skill file
4. **For cross-cutting concerns**: 07 (permissions), 08 (settings), 11 (infra) span multiple modules

## Architecture Quick Reference

```
User Input → CLI Entry (05) → Query Loop (01) → Tools (02) → Services (04)
                                    ↕                ↕
                              State (01)      Tasks (03)
                                    ↕                ↕
                              UI (06)         Multi-Agent (10)
                                    ↕
                    Permissions (07) + Settings (08) + Plugins (09)
                                    ↕
                            Infrastructure (11)
```

## Technology Stack

- **Runtime**: Bun (compile-time feature flags, MACRO inlining)
- **Language**: TypeScript
- **UI**: React + Custom Ink (vendored terminal reconciler)
- **CLI**: Commander.js
- **AI**: Anthropic SDK + MCP Protocol
- **Observability**: OpenTelemetry
- **Validation**: Zod v4

## Codebase Stats

- ~1902 source files
- ~565 utility files
- ~38 tool implementations
- ~90 slash commands
- ~44 plugin infrastructure files
- 7 task types
- 4 MCP transports (stdio/SSE/HTTP/WS)
- 3 swarm backends (tmux/iTerm/in-process)
