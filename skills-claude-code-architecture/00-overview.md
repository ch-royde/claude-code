# Claude Code Architecture — Overview

## Trigger

Use this skill when you need to understand the overall architecture of Claude Code, its module boundaries, technology stack, or how the major subsystems relate to each other.

---

## 1. What Is Claude Code

Claude Code is Anthropic's official **AI coding assistant CLI tool**. It is a full-featured terminal-based interactive AI Agent capable of reading/writing files, executing shell commands, searching code, calling MCP tools, managing tasks, and coordinating multi-agent workflows — all from within a terminal or IDE integration.

## 2. Technology Stack

| Layer | Technology |
|-------|-----------|
| Language | TypeScript (primary), minor JavaScript |
| Runtime / Bundler | **Bun** (`bun:bundle` feature flags, `MACRO.VERSION` build-time inlining) |
| Terminal UI | **React + Custom Ink** (vendored reconciler in `src/ink/`, not the npm `ink` package) |
| CLI Framework | `@commander-js/extra-typings` |
| AI SDK | `@anthropic-ai/sdk`, `@anthropic-ai/claude-agent-sdk` |
| MCP Protocol | `@modelcontextprotocol/sdk` (server + client, stdio/SSE/HTTP/WS transports) |
| Observability | `@opentelemetry/api` (full traces / metrics / logs pipeline) |
| Schema Validation | `zod/v4` |
| Utilities | `chalk`, `lodash-es`, `axios`, `diff`, `qrcode`, `type-fest` |

## 3. Project Scale

- **~1902 source files** under `src/`
- **Main entry**: `src/main.tsx` (4684 lines — CLI command definitions, argument parsing, session init)
- **CLI bootstrap**: `src/entrypoints/cli.tsx` (fast-path optimization, zero-import version check)
- No `package.json` in the extracted tree (source-only snapshot from `src.zip`)

## 4. High-Level Module Map

```
src/
├── main.tsx                  # Primary entry — CLI commands, arg parsing, session bootstrap
├── entrypoints/              # Multiple entry points (CLI, MCP Server, SDK)
├── QueryEngine.ts            # SDK/headless session engine (wraps query loop)
├── query.ts                  # Core multi-turn agent conversation loop
├── Tool.ts                   # Tool base type definitions & ToolUseContext contract
├── Task.ts                   # Task abstraction (local/remote/dream/teammate)
├── state/                    # Application state (Flux-like store + onChange side effects)
│
├── tools/                    # 38+ tool implementations (Agent, Bash, File*, MCP, Web*, etc.)
├── commands/                 # 90+ slash commands (compact, mcp, review, doctor, etc.)
├── tasks/                    # Task type implementations (LocalAgent, Remote, Dream, etc.)
│
├── services/                 # Core service layer
│   ├── api/                  # Anthropic API communication (client, streaming, retry)
│   ├── mcp/                  # MCP client (multi-transport, OAuth, elicitation)
│   ├── lsp/                  # Language Server Protocol integration
│   ├── compact/              # Context compaction engine
│   ├── analytics/            # GrowthBook + telemetry + Datadog
│   ├── oauth/                # OAuth2 PKCE flow
│   └── tips/                 # Contextual tip system
│
├── components/               # Terminal UI components (React + custom Ink)
│   ├── design-system/        # Pane, Dialog, Tabs, Theme, etc.
│   ├── messages/             # Message type renderers
│   ├── PromptInput/          # Multi-mode input (vim, paste, @-refs, slash, voice)
│   └── ...
│
├── ink/                      # Custom terminal rendering engine (reconciler + Yoga layout)
├── screens/                  # Top-level route screens (REPL, Doctor, Resume)
│
├── utils/                    # 565+ utility files
│   ├── permissions/          # Permission system (modes, rules, classifiers)
│   ├── settings/             # Settings merge (user/project/local/flag/policy + MDM)
│   ├── plugins/              # Plugin loading, caching, marketplace
│   ├── skills/               # Skill hot-reload & file watching
│   ├── swarm/                # Multi-agent swarm (tmux/iTerm/in-process backends)
│   ├── model/                # Model management (aliases, providers, capabilities)
│   ├── hooks/                # Hook system (pre/post tool, permission, sampling)
│   ├── telemetry/            # OpenTelemetry instrumentation
│   ├── git/                  # Git operations (subprocess + raw .git parsing)
│   └── ...
│
├── coordinator/              # Coordinator mode (single-process multi-worker)
├── bridge/                   # Remote REPL bridge (JWT, SSE, polling)
├── plugins/                  # Built-in plugin registry
├── skills/                   # Skill loading & bundled skills
├── bootstrap/                # Process-level singleton state
├── constants/                # Prompts, API limits, tool names
├── context/                  # React UI contexts (modal, mailbox, voice, fps)
├── context.ts                # Model context builder (git snapshot, CLAUDE.md)
├── migrations/               # Config migration scripts (model rename chains)
├── types/                    # Shared type definitions (message, permissions, tools)
└── voice/                    # Voice input support
```

## 5. Data Flow Overview

```
User Input (terminal / SDK / bridge)
    │
    ▼
┌─────────────────────────────────────┐
│  CLI Entry (cli.tsx → main.tsx)      │
│  or SDK Entry (QueryEngine)          │
│  or MCP Entry (mcp.ts)              │
└──────────────┬──────────────────────┘
               │
               ▼
┌──────────────────────────────────────┐
│  processUserInput (slash commands,   │
│  attachments, @-references)          │
└──────────────┬───────────────────────┘
               │
               ▼
┌──────────────────────────────────────┐
│  query() — async generator loop      │
│  ┌─ prepareMessages (budget, snip)   │
│  ├─ autocompact / microcompact       │
│  ├─ callModel (streaming API)        │
│  ├─ consume stream events            │
│  ├─ runTools (parallel / sequential) │
│  ├─ append results to messages       │
│  └─ loop until Terminal or maxTurns  │
└──────────────┬───────────────────────┘
               │
               ▼
┌──────────────────────────────────────┐
│  AppState (Flux-like store)          │
│  ← tools read/write via             │
│    ToolUseContext.get/setAppState    │
│  → onChangeAppState side effects    │
└──────────────────────────────────────┘
               │
               ▼
       Terminal UI (Ink) / SDK output / NDJSON
```

## 6. Key Architectural Patterns

1. **Startup Layering**: Fast-path (zero imports) → feature DCE → lazy dynamic imports → memoized expensive lists
2. **Async Generator Pipeline**: `submitMessage` → `query` → `queryLoop` use `yield` to push stream events and messages outward
3. **Flux-like State**: `getState`/`setState(updater)` + subscribe + `onChangeAppState` side-effect layer
4. **Dependency Injection**: `QueryEngineConfig`, `QueryParams.deps`, `getAppState`/`setAppState` injected everywhere
5. **Feature Flag DCE**: Bun's `feature()` macro enables compile-time dead code elimination for internal-only features
6. **Protocol Decoupling**: TUI (Ink) and headless/SDK (NDJSON + Zod schemas) share domain logic with different shells
7. **Command Trifecta**: `prompt` (goes to model) / `local` (async pure function) / `local-jsx` (returns React node)
8. **Strategy Pattern for Tools**: Each tool is an independent directory implementing the same `Tool<I,O,P>` interface
9. **State Machine**: `queryLoop` uses `State` + `transition` + multiple `continue`/`return { reason }` branches

## 7. Skills Series Index

| # | Skill File | Covers |
|---|-----------|--------|
| 00 | `00-overview.md` | This file — project overview & architecture map |
| 01 | `01-core-loop.md` | Query engine, conversation loop, state management |
| 02 | `02-tool-system.md` | Tool architecture, registration, execution pipeline |
| 03 | `03-task-system.md` | Task types, lifecycle, async/sync execution |
| 04 | `04-services.md` | API, MCP, LSP, compact, analytics, OAuth |
| 05 | `05-cli-commands.md` | CLI entrypoints, command system, routing |
| 06 | `06-terminal-ui.md` | Custom Ink engine, components, screens, design system |
| 07 | `07-permissions.md` | Permission model, classifiers, denial tracking |
| 08 | `08-settings-config.md` | Settings merge, config, MDM, managed settings |
| 09 | `09-plugins-skills.md` | Plugin system, skill system, hot-reload |
| 10 | `10-multi-agent.md` | Swarm, coordinator, teammate, in-process |
| 11 | `11-infra-utils.md` | Telemetry, hooks, git, bootstrap state, bridge |
