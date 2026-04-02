# Claude Code — Architecture & Agent Logic

> A comprehensive architecture document for Claude Code, Anthropic's AI coding assistant CLI tool.
> Covers system design, agent loop, multi-agent orchestration, and all major subsystems.

---

## Table of Contents

1. [High-Level Overview](#1-high-level-overview)
2. [System Architecture Wireframe](#2-system-architecture-wireframe)
3. [Startup & Entry Points](#3-startup--entry-points)
4. [Core Agent Loop (query engine)](#4-core-agent-loop)
5. [Tool System](#5-tool-system)
6. [Task System & Multi-Agent Orchestration](#6-task-system--multi-agent-orchestration)
7. [Services Layer](#7-services-layer)
8. [Permission System](#8-permission-system)
9. [Terminal UI (Custom Ink)](#9-terminal-ui)
10. [State Management](#10-state-management)
11. [Settings, Config & Plugins](#11-settings-config--plugins)
12. [Infrastructure & Utilities](#12-infrastructure--utilities)

---

## 1. High-Level Overview

### Technology Stack

| Layer              | Technology                                                  |
|--------------------|-------------------------------------------------------------|
| Language           | TypeScript (~1902 source files)                             |
| Runtime / Bundler  | **Bun** (`bun:bundle` feature flags, `MACRO.VERSION`)      |
| Terminal UI        | **React + Custom Ink** (vendored reconciler + Yoga layout)  |
| CLI Framework      | `@commander-js/extra-typings`                               |
| AI SDK             | `@anthropic-ai/sdk`, `@anthropic-ai/claude-agent-sdk`      |
| MCP Protocol       | `@modelcontextprotocol/sdk` (stdio/SSE/HTTP/WS transports) |
| Observability      | `@opentelemetry/api` (traces / metrics / logs)              |
| Schema Validation  | `zod/v4`                                                    |

### Core Design Principles

- **Async Generator Pipeline**: The entire conversation loop is an `AsyncGenerator` that yields stream events
- **Flux-like State**: Single store with `getState`/`setState(updater)` + subscriber pattern
- **Strategy Pattern for Tools**: Each tool is an independent module implementing `Tool<I,O,P>`
- **Feature Flag DCE**: Bun's `feature()` macro enables compile-time dead code elimination
- **Protocol Decoupling**: TUI (Ink) and headless/SDK (NDJSON) share domain logic with different shells

---

## 2. System Architecture Wireframe

### 2.1 Top-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          ENTRY LAYER                                        │
│                                                                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌───────────────┐  │
│  │  cli.tsx      │  │ QueryEngine  │  │  mcp.ts      │  │  bridge/      │  │
│  │ (Interactive) │  │ (SDK/Headless)│  │ (MCP Server) │  │ (Remote REPL) │  │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘  └──────┬────────┘  │
│         │                 │                  │                  │           │
└─────────┼─────────────────┼──────────────────┼──────────────────┼───────────┘
          │                 │                  │                  │
          ▼                 ▼                  ▼                  ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                         CORE AGENT LAYER                                    │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                      query() — Async Generator Loop                 │   │
│  │                                                                     │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌───────────────────┐  │   │
│  │  │ Prepare  │→ │  Call    │→ │  Stream  │→ │  Execute Tools    │  │   │
│  │  │ Messages │  │  Model   │  │  Events  │  │  (parallel/seq)   │  │   │
│  │  └──────────┘  └──────────┘  └──────────┘  └───────────────────┘  │   │
│  │       ↑                                              │            │   │
│  │       └──────────────── loop ────────────────────────┘            │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  ┌─────────────┐  ┌─────────────┐  ┌────────────────┐                     │
│  │ AppState    │  │ AutoCompact │  │ Context Builder │                     │
│  │ (Flux Store)│  │ Engine      │  │ (system+user)  │                     │
│  └─────────────┘  └─────────────┘  └────────────────┘                     │
└─────────────────────────────────────────────────────────────────────────────┘
          │                 │                  │
          ▼                 ▼                  ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                          TOOL LAYER (38+ tools)                             │
│                                                                             │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐            │
│  │  Agent  │ │  Bash   │ │  File*  │ │  MCP    │ │  Web*   │  ...       │
│  │  Tool   │ │  Tool   │ │  Tools  │ │  Tool   │ │  Tools  │            │
│  └────┬────┘ └─────────┘ └─────────┘ └────┬────┘ └─────────┘            │
│       │                                    │                              │
└───────┼────────────────────────────────────┼──────────────────────────────┘
        │                                    │
        ▼                                    ▼
┌─────────────────────┐    ┌────────────────────────────────────────────────┐
│  TASK SYSTEM         │    │              SERVICES LAYER                    │
│                      │    │                                                │
│  ┌────────────────┐ │    │  ┌──────────┐ ┌──────┐ ┌──────┐ ┌──────────┐│
│  │ LocalAgent     │ │    │  │ API      │ │ MCP  │ │ LSP  │ │ Compact  ││
│  │ RemoteAgent    │ │    │  │ Client   │ │ Hub  │ │      │ │ Engine   ││
│  │ InProcess TM   │ │    │  │ (stream) │ │(4tx) │ │      │ │          ││
│  │ DreamTask      │ │    │  └──────────┘ └──────┘ └──────┘ └──────────┘│
│  │ LocalShell     │ │    │  ┌──────────┐ ┌──────┐ ┌────────────────────┐│
│  └────────────────┘ │    │  │ OAuth    │ │ Tips │ │ Analytics/Telemetry││
│                      │    │  └──────────┘ └──────┘ └────────────────────┘│
└─────────────────────┘    └────────────────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                     MULTI-AGENT ORCHESTRATION                               │
│                                                                             │
│  ┌─────────────────────────┐    ┌─────────────────────────────────────┐   │
│  │     Coordinator Mode     │    │          Swarm Backends              │   │
│  │  (single-process, XML    │    │                                     │   │
│  │   task notifications)    │    │  ┌───────┐ ┌───────┐ ┌───────────┐│   │
│  └─────────────────────────┘    │  │ tmux  │ │ iTerm │ │in-process ││   │
│                                  │  │ panes │ │ panes │ │ teammate  ││   │
│                                  │  └───────┘ └───────┘ └───────────┘│   │
│                                  └─────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                     CROSS-CUTTING CONCERNS                                  │
│                                                                             │
│  ┌──────────┐  ┌───────────┐  ┌──────────┐  ┌──────────┐  ┌────────────┐│
│  │Permission │  │ Settings  │  │  Hooks   │  │ Plugins  │  │ Telemetry  ││
│  │ System   │  │ (multi-   │  │ (pre/    │  │ & Skills │  │ (OTel)     ││
│  │ (modes,  │  │  source   │  │  post    │  │          │  │            ││
│  │  rules,  │  │  merge)   │  │  tool)   │  │          │  │            ││
│  │  auto)   │  │           │  │          │  │          │  │            ││
│  └──────────┘  └───────────┘  └──────────┘  └──────────┘  └────────────┘│
└─────────────────────────────────────────────────────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                       PRESENTATION LAYER                                    │
│                                                                             │
│  ┌──────────────────────────────────────────────────┐                      │
│  │          Custom Ink Engine (Terminal UI)          │                      │
│  │                                                  │                      │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────────┐  │  ┌──────────────┐   │
│  │  │  REPL    │  │ Design   │  │ PromptInput  │  │  │  SDK / NDJSON │   │
│  │  │  Screen  │  │ System   │  │ (vim,@-ref)  │  │  │  (headless)  │   │
│  │  └──────────┘  └──────────┘  └──────────────┘  │  └──────────────┘   │
│  └──────────────────────────────────────────────────┘                      │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Module Dependency Graph

```
                    ┌──────────────┐
                    │  cli.tsx     │
                    │  (bootstrap) │
                    └──────┬───────┘
                           │
                    ┌──────▼───────┐
                    │   main.tsx   │
                    │  (Commander) │
                    └──────┬───────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
     ┌────────▼──┐  ┌──────▼──┐  ┌─────▼──────┐
     │ launchRepl│  │  print  │  │ QueryEngine│
     │ (TUI)    │  │ (pipe)  │  │  (SDK)     │
     └────┬─────┘  └────┬────┘  └─────┬──────┘
          │              │             │
          └──────────────┼─────────────┘
                         │
                  ┌──────▼──────┐
                  │   query()   │◄──── State Machine
                  │ (generator) │      while(true) {
                  └──────┬──────┘        prepare → call → stream → tools
                         │             }
            ┌────────────┼────────────┐
            │            │            │
     ┌──────▼──┐  ┌──────▼──┐  ┌─────▼──────┐
     │callModel│  │runTools │  │autoCompact │
     │(stream) │  │(parallel)│  │(threshold) │
     └────┬────┘  └────┬────┘  └────────────┘
          │            │
     ┌────▼────┐  ┌────▼──────┐
     │API svc  │  │Tool impls │
     │(retry,  │  │(38+ tools)│
     │ stream) │  └───────────┘
     └─────────┘
```

---

## 3. Startup & Entry Points

### 3.1 Bootstrap Flow

```
┌──────────────────────────────────────────────────────────────────┐
│                     cli.tsx  (Process Entry)                      │
│                                                                  │
│  1. Fast-path: --version → print & exit (zero imports)           │
│  2. Load startupProfiler                                         │
│  3. Feature-gated fast paths:                                    │
│     ├── dump-system-prompt                                       │
│     ├── chrome MCP                                               │
│     ├── daemon-worker / bridge / daemon                          │
│     ├── background sessions                                      │
│     ├── template jobs                                            │
│     ├── environment-runner / self-hosted-runner                  │
│     └── tmux+worktree / --bare                                   │
│  4. startCapturingEarlyInput()                                   │
│  5. Dynamic import → main.tsx                                    │
│  6. await cliMain()                                              │
└──────────────────────────┬───────────────────────────────────────┘
                           │
┌──────────────────────────▼───────────────────────────────────────┐
│                     main.tsx  (CLI Definition)                    │
│                                                                  │
│  1. Side-effects: profileCheckpoint, MDM prefetch, keychain      │
│  2. Commander program definition (90+ commands)                  │
│  3. init() → trust dialog, telemetry, policy, settings           │
│  4. processUserInput → slash commands, attachments, @-refs       │
│  5. launchRepl() (interactive) OR print mode (pipe)              │
└──────────────────────────────────────────────────────────────────┘
```

### 3.2 Entry Point Matrix

| Entry Point                | Mode              | Output         |
|----------------------------|-------------------|----------------|
| `cli.tsx → main.tsx`       | Interactive REPL  | Terminal UI    |
| `cli.tsx → main.tsx -p`    | Print/Pipe        | Stdout stream  |
| `QueryEngine`              | SDK / Headless    | NDJSON events  |
| `entrypoints/mcp.ts`       | MCP Server        | JSON-RPC       |
| `bridge/`                  | Remote REPL       | SSE/WebSocket  |

---

## 4. Core Agent Loop

### 4.1 query() — The Heart of the Agent

The agent's brain is `query()` in `src/query.ts`. It's an **async generator** that implements
a **state machine** inside a `while(true)` loop:

```
┌──────────────────────────────────────────────────────────────────────────┐
│                        query() State Machine                              │
│                                                                          │
│  ┌─────────────────┐                                                    │
│  │  PREPARE PHASE   │                                                    │
│  │                  │                                                    │
│  │  1. getMessagesAfterCompactBoundary()                                │
│  │  2. applyToolResultBudget()                                          │
│  │  3. snipCompactIfNeeded() [optional]                                 │
│  │  4. microcompact() [cache edit pinning]                              │
│  │  5. applyCollapsesIfNeeded() [context collapse]                      │
│  │  6. appendSystemContext()                                            │
│  │  7. autocompact() [if threshold exceeded]                            │
│  └────────┬─────────┘                                                    │
│           │                                                              │
│  ┌────────▼─────────┐                                                    │
│  │  CALL MODEL       │                                                    │
│  │                   │                                                    │
│  │  deps.callModel() → Stream<BetaRawMessageStreamEvent>                │
│  │  ├── yields StreamEvent to outer consumer                            │
│  │  ├── accumulates tool_use blocks                                     │
│  │  └── handles content_block_delta (text, thinking, tool input)        │
│  └────────┬──────────┘                                                    │
│           │                                                              │
│  ┌────────▼──────────┐                                                    │
│  │  EXECUTE TOOLS     │                                                    │
│  │                    │                                                    │
│  │  Option A: StreamingToolExecutor (parallel during stream)             │
│  │  Option B: runTools() (after stream completes)                        │
│  │                                                                      │
│  │  For each tool_use block:                                             │
│  │    ├── hasPermissionsToUseTool() → allow/deny/ask                    │
│  │    ├── tool.call(input, context) → ToolResult                        │
│  │    ├── yield user message (tool_result)                              │
│  │    └── merge newContext into toolUseContext                           │
│  └────────┬──────────┘                                                    │
│           │                                                              │
│  ┌────────▼──────────┐                                                    │
│  │  TRANSITION        │     ┌──────────────────────────┐                 │
│  │                    │     │   Terminal Reasons:       │                 │
│  │  needsFollowUp?───┼──NO─│   completed, aborted,    │                 │
│  │       │            │     │   max_turns, model_error,│                 │
│  │      YES           │     │   hook_stopped, ...      │                 │
│  │       │            │     └──────────────────────────┘                 │
│  │       ▼            │                                                  │
│  │  state.transition  │                                                  │
│  │  = 'next_turn'     │                                                  │
│  │       │            │                                                  │
│  │       ▼            │                                                  │
│  │  continue ─────────┼──────────────► (back to PREPARE PHASE)           │
│  └────────────────────┘                                                  │
│                                                                          │
│  Recovery Paths:                                                         │
│  ├── 413 overflow → reactiveCompact → retry                             │
│  ├── max_output_tokens → escalate limit → recovery message              │
│  ├── FallbackTriggeredError → switch model → retry                      │
│  └── hook_stopped → drain pending → terminal                            │
└──────────────────────────────────────────────────────────────────────────┘
```

### 4.2 State Variables Inside the Loop

| Variable                     | Purpose                                            |
|------------------------------|----------------------------------------------------|
| `messages`                   | Full conversation history (mutable array)          |
| `toolUseContext`             | Injected context for tool execution                |
| `autoCompactTracking`        | Token counts, compact boundaries, turn counters    |
| `maxOutputTokensRecoveryCount` | Recovery attempts for truncated responses         |
| `hasAttemptedReactiveCompact` | Guard against infinite reactive compact loops      |
| `transition`                 | Last transition reason (for debugging/guards)      |
| `turnCount`                  | Current turn number within the query               |
| `stopHookActive`             | Whether a stop hook is blocking                    |

### 4.3 QueryEngine vs Interactive REPL

```
┌─────────────────────────────┐     ┌──────────────────────────────┐
│      Interactive REPL        │     │       QueryEngine (SDK)       │
│                              │     │                              │
│  processUserInput            │     │  processUserInput            │
│       │                      │     │       │                      │
│  launchRepl()                │     │  submitMessage()             │
│       │                      │     │       │                      │
│  REPL screen (Ink)           │     │  for await (query(...))      │
│       │                      │     │       │                      │
│  for await (query(...))      │     │  normalizeMessage → yield    │
│       │                      │     │       │                      │
│  render in terminal UI       │     │  SDK event types:            │
│  (messages, tool use,        │     │  - stream_event              │
│   permissions dialog)        │     │  - compact_boundary          │
│                              │     │  - result (success/error)    │
│  setToolJSX ← React nodes   │     │  - tool_use_summary          │
│  isNonInteractive = false    │     │  isNonInteractive = true     │
└──────────────────────────────┘     └──────────────────────────────┘
```

---

## 5. Tool System

### 5.1 Tool Interface

```
┌──────────────────────────────────────────────────────────────────┐
│                   Tool<Input, Output, Progress>                   │
│                                                                  │
│  ┌──────────────┐  ┌───────────────────┐  ┌───────────────────┐ │
│  │ Identity      │  │ Schema & Typing   │  │ Runtime           │ │
│  │               │  │                   │  │                   │ │
│  │ name          │  │ inputSchema       │  │ call(input, ctx)  │ │
│  │ aliases[]     │  │ (Zod → JSON)      │  │   → ToolResult    │ │
│  │ description   │  │                   │  │                   │ │
│  │ group         │  │ mapToolResult     │  │ checkPermissions  │ │
│  │               │  │ ToBlockParam()    │  │ isEnabled()       │ │
│  │               │  │                   │  │ isReadOnly()      │ │
│  │               │  │                   │  │ isConcurrencySafe │ │
│  └──────────────┘  └───────────────────┘  └───────────────────┘ │
│                                                                  │
│  ┌──────────────────────────┐  ┌─────────────────────────────┐  │
│  │ UI Rendering              │  │ Permission / Classification │  │
│  │                           │  │                             │  │
│  │ renderToolUseMessage()    │  │ toAutoClassifierInput()     │  │
│  │ renderResultMessage()     │  │ backfillObservableInput()   │  │
│  │ renderToolUseInputDetail()│  │ userFacingName()            │  │
│  └──────────────────────────┘  └─────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────┘
```

### 5.2 Tool Catalog (38+ tools)

```
┌──────────────────────────────────────────────────────────────────────────┐
│                          Built-in Tools                                   │
│                                                                          │
│  ┌─ Agent & Task ──────────────────────────────────────────────────────┐│
│  │  AgentTool        — Spawn sub-agents (fork/async/coordinator)      ││
│  │  TaskStopTool     — Stop running tasks                             ││
│  │  SendMessageTool  — Send messages to running agents                ││
│  │  TodoWriteTool    — Structured TODO tracking                       ││
│  └─────────────────────────────────────────────────────────────────────┘│
│                                                                          │
│  ┌─ Shell & System ────────────────────────────────────────────────────┐│
│  │  BashTool         — Execute shell commands                         ││
│  │  PowerShellTool   — Windows PowerShell                             ││
│  │  ScheduleCronTool — Schedule recurring tasks                       ││
│  └─────────────────────────────────────────────────────────────────────┘│
│                                                                          │
│  ┌─ File Operations ───────────────────────────────────────────────────┐│
│  │  FileReadTool     — Read files (with line range support)           ││
│  │  FileWriteTool    — Write/create files                             ││
│  │  FileEditTool     — Surgical string replacement                    ││
│  │  GlobTool         — Find files by pattern                          ││
│  │  GrepTool         — Search file contents (ripgrep)                 ││
│  │  NotebookEditTool — Edit Jupyter notebooks                         ││
│  └─────────────────────────────────────────────────────────────────────┘│
│                                                                          │
│  ┌─ Web & Network ─────────────────────────────────────────────────────┐│
│  │  WebSearchTool    — Web search                                     ││
│  │  WebFetchTool     — Fetch URL content                              ││
│  └─────────────────────────────────────────────────────────────────────┘│
│                                                                          │
│  ┌─ MCP (Model Context Protocol) ──────────────────────────────────────┐│
│  │  MCPTool          — Call MCP server tools (dynamic registration)    ││
│  │  ListMcpResources — List MCP resources                             ││
│  │  ReadMcpResource  — Read MCP resource                              ││
│  └─────────────────────────────────────────────────────────────────────┘│
│                                                                          │
│  ┌─ Special / Internal ────────────────────────────────────────────────┐│
│  │  LSPTool          — Language Server Protocol queries                ││
│  │  SkillTool        — Load/execute skills                            ││
│  │  WorkflowTool     — Workflow execution                             ││
│  │  EnterWorktreeTool— Git worktree isolation                         ││
│  │  SyntheticOutputTool — Structured output                           ││
│  └─────────────────────────────────────────────────────────────────────┘│
└──────────────────────────────────────────────────────────────────────────┘
```

### 5.3 Tool Registration & Resolution

```
getAllBaseTools()                    getTools(permissionContext)
      │                                      │
      │  [all 38+ tool instances]            │  Filter by:
      │                                      │  ├── SIMPLE mode → [Bash, Read, Edit]
      ▼                                      │  ├── filterToolsByDenyRules
assembleToolPool()                           │  ├── REPL_ONLY_TOOLS filter
      │                                      │  └── isEnabled() check
      │  Sort + uniqBy('name')               │
      │  (built-in wins over MCP)            ▼
      ▼                                 Final tool list
  [built-in] ++ [MCP tools]            for model API call
```

---

## 6. Task System & Multi-Agent Orchestration

### 6.1 Task Type Hierarchy

```
┌──────────────────────────────────────────────────────────────────────┐
│                         TaskType Union                                │
│                                                                      │
│  ┌──────────────┐  ┌──────────────┐  ┌───────────────────────────┐ │
│  │ local_bash   │  │ local_agent  │  │ in_process_teammate       │ │
│  │              │  │              │  │                           │ │
│  │ Shell cmd    │  │ Sub-agent    │  │ Same-process teammate    │ │
│  │ execution    │  │ with own     │  │ with shared infra but    │ │
│  │              │  │ query() loop │  │ isolated context          │ │
│  └──────────────┘  └──────────────┘  └───────────────────────────┘ │
│                                                                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐             │
│  │ remote_agent │  │ dream        │  │ local_workflow│             │
│  │              │  │              │  │              │             │
│  │ Teleport /   │  │ Auto-dream   │  │ Workflow     │             │
│  │ cloud session│  │ background   │  │ execution    │             │
│  └──────────────┘  └──────────────┘  └──────────────┘             │
│                                                                      │
│  Task Lifecycle:  pending → running → completed | failed | killed   │
└──────────────────────────────────────────────────────────────────────┘
```

### 6.2 Agent Spawning Flow

```
┌──────────────────────────────────────────────────────────────────────────┐
│                    AgentTool.call() Decision Tree                         │
│                                                                          │
│  Input: { prompt, subagent_type?, run_in_background?, ... }              │
│                                                                          │
│  ┌─────────────────────────────┐                                        │
│  │ Is Coordinator Mode ON?     │                                        │
│  └─────────┬──────────┬────────┘                                        │
│           YES         NO                                                 │
│            │           │                                                 │
│            ▼           ▼                                                 │
│  ┌─────────────┐  ┌──────────────────────┐                              │
│  │ Async Agent │  │ Is Swarm enabled?     │                              │
│  │ (always     │  └──────┬───────┬───────┘                              │
│  │  background)│        YES      NO                                     │
│  └─────────────┘         │       │                                      │
│                          ▼       ▼                                       │
│              ┌────────────┐  ┌──────────────────────────┐               │
│              │spawnTeammate│  │ Is Fork Experiment ON?   │               │
│              │(pane or     │  └──────┬──────────┬───────┘               │
│              │ in-process) │        YES         NO                       │
│              └────────────┘         │           │                        │
│                                     ▼           ▼                        │
│                         ┌────────────┐  ┌─────────────────┐             │
│                         │Fork subagent│  │run_in_background?│            │
│                         │(same process│  └──────┬────┬─────┘            │
│                         │ forked msgs)│        YES   NO                  │
│                         └────────────┘         │     │                   │
│                                                ▼     ▼                   │
│                                    ┌──────────┐ ┌──────────┐            │
│                                    │ Async    │ │ Sync     │            │
│                                    │ Agent    │ │ Agent    │            │
│                                    │(register │ │(register │            │
│                                    │ +notify) │ │ +await)  │            │
│                                    └──────────┘ └──────────┘            │
└──────────────────────────────────────────────────────────────────────────┘
```

### 6.3 Multi-Agent Communication

```
┌───────────────────────────────────────────────────────────────────────┐
│                 Parent ←→ Child Communication                         │
│                                                                       │
│  ┌─────────────────┐          ┌──────────────────────┐               │
│  │  PARENT (main)   │          │   CHILD (sub-agent)   │               │
│  │                  │          │                      │               │
│  │  ┌────────────┐ │  Send    │  ┌────────────────┐ │               │
│  │  │SendMessage │─┼──Message──►  │pendingMessages │ │               │
│  │  │Tool        │ │          │  │queue           │ │               │
│  │  └────────────┘ │          │  └───────┬────────┘ │               │
│  │                  │          │          │          │               │
│  │                  │          │  drainPendingMsgs() │               │
│  │                  │          │          │          │               │
│  │                  │          │  ┌───────▼────────┐ │               │
│  │                  │  Notify  │  │  query() loop  │ │               │
│  │  ┌────────────┐ │◄─(XML)───┼──│  runs tools    │ │               │
│  │  │ <task-     │ │          │  │  yields result │ │               │
│  │  │ notification>│          │  └────────────────┘ │               │
│  │  └────────────┘ │          │                      │               │
│  │                  │          │  Transcript: disk    │               │
│  │  Appears as     │          │  sidechain file      │               │
│  │  user message   │          │                      │               │
│  └─────────────────┘          └──────────────────────┘               │
│                                                                       │
│  Abort chain: parent.abort() → childAbortController.abort()          │
│               (via createChildAbortController)                        │
└───────────────────────────────────────────────────────────────────────┘
```

### 6.4 Coordinator Mode vs Swarm

```
┌─────────────────────────────────┐  ┌─────────────────────────────────┐
│        COORDINATOR MODE          │  │          SWARM MODE              │
│                                  │  │                                  │
│  Single process, single LLM      │  │  Multiple processes or threads   │
│                                  │  │                                  │
│  ┌──────────────────────────┐   │  │  ┌──────────────────────────┐  │
│  │   Main LLM (Coordinator)  │   │  │  │    Leader Process         │  │
│  │                           │   │  │  │                           │  │
│  │  System prompt defines:   │   │  │  │  Spawns teammates via:   │  │
│  │  - orchestration role     │   │  │  │  ├── tmux panes           │  │
│  │  - parallel Agent launch  │   │  │  │  ├── iTerm panes          │  │
│  │  - SendMessage for follow │   │  │  │  └── in-process threads   │  │
│  │  - XML notifications      │   │  │  │                           │  │
│  └────────────┬──────────────┘   │  │  └────────────┬──────────────┘  │
│               │                  │  │               │                  │
│        ┌──────┼──────┐           │  │        ┌──────┼──────┐          │
│        ▼      ▼      ▼           │  │        ▼      ▼      ▼          │
│    ┌──────┐┌──────┐┌──────┐     │  │   ┌──────┐┌──────┐┌──────┐     │
│    │Worker││Worker││Worker│     │  │   │ Mate ││ Mate ││ Mate │     │
│    │ (LA) ││ (LA) ││ (LA) │     │  │   │(pane)││(pane)││(proc)│     │
│    └──────┘└──────┘└──────┘     │  │   └──────┘└──────┘└──────┘     │
│                                  │  │                                  │
│  Communication:                  │  │  Communication:                  │
│  - XML <task-notification>       │  │  - Mailbox (filesystem)          │
│  - pendingMessages queue         │  │  - Team files                    │
│  - Shared AppState.tasks         │  │  - SendMessage tool              │
│                                  │  │  - Shared filesystem             │
│  Pros: Single context, cheaper   │  │  Pros: True parallelism,        │
│  Cons: Serialized execution      │  │        visible terminals         │
└─────────────────────────────────┘  └─────────────────────────────────┘
```

---

## 7. Services Layer

### 7.1 API Client Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                    API Communication Flow                          │
│                                                                  │
│  query() ──► deps.callModel()                                    │
│                   │                                              │
│                   ▼                                              │
│  ┌────────────────────────────────────────────────────────┐     │
│  │  getAnthropicClient()                                  │     │
│  │                                                        │     │
│  │  Selects provider based on env:                        │     │
│  │  ├── Anthropic (direct) ← default                     │     │
│  │  ├── AnthropicBedrock  ← AWS_REGION set               │     │
│  │  ├── AnthropicVertex   ← GCP config                   │     │
│  │  └── AnthropicFoundry  ← Foundry config               │     │
│  └────────────────────────────┬───────────────────────────┘     │
│                               │                                  │
│                               ▼                                  │
│  ┌────────────────────────────────────────────────────────┐     │
│  │  withRetry() — AsyncGenerator<SystemErrorMsg, Stream>  │     │
│  │                                                        │     │
│  │  Handles:                                              │     │
│  │  ├── 401 → OAuth refresh, credential rebuild           │     │
│  │  ├── 429 → Retry-After, cooldown, fast-mode throttle   │     │
│  │  ├── 529 → Overloaded, optional fallback model         │     │
│  │  ├── ECONNRESET → Disable keep-alive, retry            │     │
│  │  └── 400 (context) → Reduce max_tokens, retry          │     │
│  │                                                        │     │
│  │  Yields SystemAPIErrorMessage during wait               │     │
│  └────────────────────────────┬───────────────────────────┘     │
│                               │                                  │
│                               ▼                                  │
│  ┌────────────────────────────────────────────────────────┐     │
│  │  Raw Stream consumption (NOT BetaMessageStream)         │     │
│  │                                                        │     │
│  │  Avoids O(n²) partial JSON parsing per delta           │     │
│  │  Manual accumulation of tool input JSON                │     │
│  │  ├── Stall detection (chunk interval monitoring)       │     │
│  │  └── Idle watchdog (optional, configurable)            │     │
│  └────────────────────────────────────────────────────────┘     │
└──────────────────────────────────────────────────────────────────┘
```

### 7.2 MCP Multi-Transport Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                    MCP Transport Strategy                          │
│                                                                  │
│  connectToServer(config) ──► switch(config.type)                 │
│                                                                  │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌────────────┐│
│  │   stdio    │  │    SSE     │  │    HTTP    │  │     WS     ││
│  │            │  │            │  │ (Streamable)│  │            ││
│  │ Subprocess │  │ EventSource│  │ Fetch+auth │  │ WebSocket  ││
│  │ stdin/out  │  │ + POST     │  │ + OAuth    │  │ + headers  ││
│  └─────┬──────┘  └─────┬──────┘  └─────┬──────┘  └─────┬──────┘│
│        │               │               │               │        │
│        └───────────────┴───────────────┴───────────────┘        │
│                              │                                   │
│                   ┌──────────▼──────────┐                       │
│                   │  MCP Client          │                       │
│                   │  (@mcp/sdk Client)   │                       │
│                   │                      │                       │
│                   │  capabilities:       │                       │
│                   │  - roots             │                       │
│                   │  - elicitation       │                       │
│                   │  - sampling          │                       │
│                   │                      │                       │
│                   │  listTools()         │                       │
│                   │  callTool()          │                       │
│                   │  listResources()     │                       │
│                   └──────────────────────┘                       │
│                                                                  │
│  Special transports:                                             │
│  ├── claudeai-proxy (claude.ai MCP proxy with fetchWithAuth)     │
│  ├── sdk (SdkControlTransport for CLI ↔ SDK bridge)              │
│  └── in-process (LinkedTransportPair for Chrome/ComputerUse)     │
└──────────────────────────────────────────────────────────────────┘
```

### 7.3 Context Compaction Engine

```
┌──────────────────────────────────────────────────────────────────┐
│                   Context Compaction Pipeline                      │
│                                                                  │
│  autoCompact() checks:                                           │
│  ├── effective_context - output_reserve > AUTOCOMPACT_BUFFER     │
│  └── consecutive failures < MAX_CONSECUTIVE_FAILURES             │
│                                                                  │
│       │                                                          │
│       ▼                                                          │
│  ┌──────────────────────────────────────────────┐               │
│  │  compactConversation()                        │               │
│  │                                               │               │
│  │  1. stripImagesFromMessages()                 │               │
│  │  2. executePreCompactHooks()                  │               │
│  │  3. groupByApiTurn()                          │               │
│  │  4. queryModelWithStreaming() → summary        │               │
│  │  5. Insert compact_boundary message            │               │
│  │  6. executePostCompactHooks()                 │               │
│  │  7. sessionMemoryCompact() [optional]          │               │
│  │  8. runPostCompactCleanup()                   │               │
│  └──────────────────────────────────────────────┘               │
│                                                                  │
│  Result: Messages before boundary are invisible to model         │
│  Token budget freed for new turns                                │
│                                                                  │
│  Related:                                                        │
│  ├── microCompact: cache edit pinning + delta compression        │
│  ├── reactiveCompact: emergency compact on 413 overflow          │
│  └── contextCollapse: fold/project without model call            │
└──────────────────────────────────────────────────────────────────┘
```

---

## 8. Permission System

### 8.1 Permission Decision Pipeline

```
┌──────────────────────────────────────────────────────────────────────────┐
│              hasPermissionsToUseTool() Pipeline                            │
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │  Phase 1: Rules & Tool-specific Checks                          │    │
│  │                                                                 │    │
│  │  1a. Global deny rules (settings, CLI, session)                 │    │
│  │  1b. Global ask rules                                           │    │
│  │      └── Exception: Bash + sandbox auto-allow                   │    │
│  │  1c. tool.checkPermissions(parsedInput, context)                │    │
│  │      └── Tool-specific: path rules, command patterns            │    │
│  │  1d-1g. Content safety checks (cannot be bypassed)              │    │
│  └─────────────────────────────────┬───────────────────────────────┘    │
│                                    │                                     │
│  ┌─────────────────────────────────▼───────────────────────────────┐    │
│  │  Phase 2: Mode-based Resolution                                 │    │
│  │                                                                 │    │
│  │  2a. bypassPermissions / plan mode → ALLOW (with updatedInput)  │    │
│  │  2b. Always-allow rules → ALLOW                                 │    │
│  │  3.  passthrough → convert to ASK                               │    │
│  └─────────────────────────────────┬───────────────────────────────┘    │
│                                    │                                     │
│  ┌─────────────────────────────────▼───────────────────────────────┐    │
│  │  Phase 3: Mode-specific Handling                                │    │
│  │                                                                 │    │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐ │    │
│  │  │  Interactive  │  │  Auto Mode   │  │  dontAsk / Headless  │ │    │
│  │  │              │  │              │  │                      │ │    │
│  │  │  Show dialog  │  │  Classifier  │  │  ASK → DENY         │ │    │
│  │  │  to user      │  │  (yolo/bash) │  │                      │ │    │
│  │  │              │  │      │       │  │  Hook:               │ │    │
│  │  │  User picks: │  │  SAFE → ALLOW│  │  PermissionRequest   │ │    │
│  │  │  allow/deny/ │  │  UNSAFE → ASK│  │  can override        │ │    │
│  │  │  always-allow│  │      │       │  │                      │ │    │
│  │  │              │  │  Denial limit │  │                      │ │    │
│  │  │              │  │  tracking     │  │                      │ │    │
│  │  └──────────────┘  └──────────────┘  └──────────────────────┘ │    │
│  └─────────────────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────────────────┘
```

### 8.2 Permission Modes

| Mode                | Behavior                                              |
|---------------------|-------------------------------------------------------|
| `default`           | Ask user for each potentially risky operation         |
| `bypassPermissions` | Allow everything (used by `--dangerously-skip-permissions`) |
| `plan`              | Read-only; writes blocked; may bypass reads            |
| `auto`              | Use classifier to auto-allow safe operations           |
| `dontAsk`           | Convert ASK to DENY (headless/SDK)                     |

---

## 9. Terminal UI

### 9.1 Custom Ink Rendering Pipeline

```
┌──────────────────────────────────────────────────────────────────┐
│                   Terminal Rendering Pipeline                      │
│                                                                  │
│  React Components (JSX)                                          │
│       │                                                          │
│       ▼                                                          │
│  ┌────────────────────────────┐                                  │
│  │  Custom Ink Reconciler     │  (vendored, not npm ink)         │
│  │  (react-reconciler)        │                                  │
│  └─────────────┬──────────────┘                                  │
│                │                                                  │
│                ▼                                                  │
│  ┌────────────────────────────┐                                  │
│  │  Virtual DOM (Ink nodes)   │                                  │
│  │  ├── ink-box               │                                  │
│  │  ├── ink-text              │                                  │
│  │  └── ink-virtual           │                                  │
│  └─────────────┬──────────────┘                                  │
│                │                                                  │
│                ▼                                                  │
│  ┌────────────────────────────┐                                  │
│  │  Yoga Layout Engine        │  CSS Flexbox in terminal         │
│  │  (facebook/yoga)           │  ├── flexDirection               │
│  │                            │  ├── padding / margin            │
│  │                            │  ├── width / height              │
│  │                            │  └── overflow handling           │
│  └─────────────┬──────────────┘                                  │
│                │                                                  │
│                ▼                                                  │
│  ┌────────────────────────────┐                                  │
│  │  Output Renderer           │                                  │
│  │  ├── ANSI escape codes     │                                  │
│  │  ├── Color (chalk)         │                                  │
│  │  ├── Unicode box drawing   │                                  │
│  │  └── Cursor management     │                                  │
│  └─────────────┬──────────────┘                                  │
│                │                                                  │
│                ▼                                                  │
│         process.stdout                                           │
└──────────────────────────────────────────────────────────────────┘
```

### 9.2 Screen & Component Hierarchy

```
┌──────────────────────────────────────────────────────────────────┐
│  App (Root)                                                       │
│  ├── FpsMetricsProvider                                          │
│  ├── StatsProvider                                               │
│  └── AppStateProvider                                            │
│      │                                                           │
│      └── REPL (Main Screen)                                      │
│          │                                                       │
│          ├── MessageList / VirtualMessageList                    │
│          │   ├── AssistantMessage (markdown, code, thinking)     │
│          │   ├── UserMessage                                     │
│          │   ├── ToolUseMessage (per-tool custom renderers)      │
│          │   └── SystemMessage (errors, compact boundaries)      │
│          │                                                       │
│          ├── PromptInput                                         │
│          │   ├── Vim mode bindings                               │
│          │   ├── @-reference autocomplete                        │
│          │   ├── Slash command completion                         │
│          │   ├── Paste detection                                 │
│          │   └── Voice input toggle                              │
│          │                                                       │
│          ├── PermissionRequest (dialog for tool approval)        │
│          ├── ElicitationDialog (MCP elicitation)                 │
│          ├── CostThresholdDialog                                 │
│          ├── SpinnerWithVerb (loading states)                    │
│          │                                                       │
│          ├── GlobalKeybindingHandlers                            │
│          ├── CancelRequestHandler                                │
│          └── Notifications (toast-like system)                   │
│                                                                  │
│  Design System:                                                  │
│  ├── Pane (bordered container)                                   │
│  ├── Dialog (modal overlay)                                      │
│  ├── Tabs (tabbed navigation)                                    │
│  ├── Theme (color tokens)                                        │
│  └── Typography (text styles)                                    │
└──────────────────────────────────────────────────────────────────┘
```

---

## 10. State Management

### 10.1 Flux-like Store

```
┌──────────────────────────────────────────────────────────────────┐
│                     Store Architecture                            │
│                                                                  │
│  createStore(initialState, onChange)                              │
│       │                                                          │
│       ▼                                                          │
│  ┌────────────────────────────────────────────────────────┐     │
│  │  Store<AppState>                                       │     │
│  │                                                        │     │
│  │  ┌──────────────────────────────────────────────────┐ │     │
│  │  │  state: AppState (DeepImmutable)                 │ │     │
│  │  │                                                  │ │     │
│  │  │  ├── settings: SettingsJson                      │ │     │
│  │  │  ├── mainLoopModel: ModelSetting                 │ │     │
│  │  │  ├── toolPermissionContext                       │ │     │
│  │  │  ├── mcp: { clients, tools, commands, resources }│ │     │
│  │  │  ├── plugins: PluginState[]                      │ │     │
│  │  │  ├── tasks: Map<taskId, TaskState>               │ │     │
│  │  │  ├── todos: TodoItem[]                           │ │     │
│  │  │  ├── notifications: Notification[]               │ │     │
│  │  │  ├── fileHistory: Map<path, FileState>           │ │     │
│  │  │  └── ... (30+ fields)                            │ │     │
│  │  └──────────────────────────────────────────────────┘ │     │
│  │                                                        │     │
│  │  Methods:                                              │     │
│  │  ├── getState() → AppState                            │     │
│  │  ├── setState(prev → next)   [Object.is check]       │     │
│  │  └── subscribe(listener)     [Set<Listener>]          │     │
│  │                                                        │     │
│  │  Side effects:                                         │     │
│  │  └── onChange({ newState, oldState }) → void           │     │
│  └────────────────────────────────────────────────────────┘     │
│                                                                  │
│  React Integration:                                              │
│  ├── AppStateProvider (holds store ref)                          │
│  ├── useAppState(selector)  — useSyncExternalStore               │
│  └── useSetAppState()       — setState only, no subscribe        │
│                                                                  │
│  Tool Integration:                                               │
│  └── ToolUseContext.getAppState / setAppState                    │
└──────────────────────────────────────────────────────────────────┘
```

---

## 11. Settings, Config & Plugins

### 11.1 Settings Merge Hierarchy

```
┌──────────────────────────────────────────────────────────────────┐
│              Settings Source Priority (low → high)                 │
│                                                                  │
│  ┌──────────────┐                                                │
│  │ Default       │  Built-in defaults                            │
│  └──────┬───────┘                                                │
│         ▼                                                        │
│  ┌──────────────┐                                                │
│  │ User Config   │  ~/.claude/settings.json                      │
│  └──────┬───────┘                                                │
│         ▼                                                        │
│  ┌──────────────┐                                                │
│  │ Project Config│  .claude/settings.json (repo-level)           │
│  └──────┬───────┘                                                │
│         ▼                                                        │
│  ┌──────────────┐                                                │
│  │ Local Config  │  .claude/settings.local.json (gitignored)     │
│  └──────┬───────┘                                                │
│         ▼                                                        │
│  ┌──────────────┐                                                │
│  │ MDM Policy    │  macOS plist / Windows registry (enterprise)  │
│  └──────┬───────┘                                                │
│         ▼                                                        │
│  ┌──────────────┐                                                │
│  │ Feature Flags │  GrowthBook remote config                     │
│  └──────┬───────┘                                                │
│         ▼                                                        │
│  ┌──────────────┐                                                │
│  │ CLI Arguments │  --model, --permission-mode, etc.             │
│  └──────┬───────┘                                                │
│         ▼                                                        │
│  ┌──────────────┐                                                │
│  │ Env Variables │  ANTHROPIC_API_KEY, CLAUDE_CODE_*, etc.       │
│  └──────────────┘                                                │
│                                                                  │
│  Merged into: AppState.settings (SettingsJson)                   │
└──────────────────────────────────────────────────────────────────┘
```

### 11.2 Plugin & Skill System

```
┌──────────────────────────────────────────────────────────────────┐
│                  Plugin / Skill Architecture                      │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │  Plugins                                                     ││
│  │                                                             ││
│  │  Source: bundled/ + marketplace + user-installed             ││
│  │                                                             ││
│  │  Loading:                                                   ││
│  │  ├── loadPlugins() → scan directories                       ││
│  │  ├── Plugin cache (LRU, invalidation via hash)              ││
│  │  └── Hot-reload via chokidar file watcher                   ││
│  │                                                             ││
│  │  Integration:                                               ││
│  │  ├── Adds tools to tool pool                                ││
│  │  ├── Adds slash commands                                    ││
│  │  ├── Registers hooks (pre/post tool, permission)            ││
│  │  └── Stored in AppState.plugins                             ││
│  └─────────────────────────────────────────────────────────────┘│
│                                                                  │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │  Skills                                                      ││
│  │                                                             ││
│  │  Source: ~/.claude/skills/ + project .claude/skills/         ││
│  │                                                             ││
│  │  Loading:                                                   ││
│  │  ├── Skill discovery via glob patterns                      ││
│  │  ├── SKILL.md files parsed for metadata                     ││
│  │  └── Hot-reload via skillChangeDetector                     ││
│  │                                                             ││
│  │  Integration:                                               ││
│  │  ├── Injected into system prompt context                    ││
│  │  ├── SkillTool for on-demand loading                        ││
│  │  └── MCP skill builders (mcpSkillBuilders.ts)               ││
│  └─────────────────────────────────────────────────────────────┘│
└──────────────────────────────────────────────────────────────────┘
```

---

## 12. Infrastructure & Utilities

### 12.1 Hook System

```
┌──────────────────────────────────────────────────────────────────┐
│                        Hook Lifecycle                              │
│                                                                  │
│  ┌────────────┐     ┌──────────────────────┐                    │
│  │ Settings   │────►│ HooksConfigManager   │                    │
│  │ hooks: []  │     │ (parse & validate)   │                    │
│  └────────────┘     └──────────┬───────────┘                    │
│                                │                                 │
│  ┌────────────┐               │                                 │
│  │ Session    │     ┌─────────▼────────────┐                    │
│  │ Function   │────►│ SessionHookStore     │                    │
│  │ Hooks      │     │ (Map<session, hooks>)│                    │
│  └────────────┘     └──────────┬───────────┘                    │
│                                │                                 │
│                     ┌──────────▼───────────┐                    │
│                     │  Hook Execution       │                    │
│                     │                       │                    │
│                     │  Events:              │                    │
│                     │  ├── PreToolUse       │                    │
│                     │  ├── PostToolUse      │                    │
│                     │  ├── PreCompact       │                    │
│                     │  ├── PostCompact      │                    │
│                     │  ├── PermissionRequest│                    │
│                     │  ├── PostSampling     │                    │
│                     │  └── Stop             │                    │
│                     │                       │                    │
│                     │  Execution:           │                    │
│                     │  ├── child_process    │                    │
│                     │  ├── FunctionHook     │                    │
│                     │  └── HttpHook         │                    │
│                     └───────────────────────┘                    │
│                                                                  │
│  Output: HookExecutionEvent → SDK / UI                           │
└──────────────────────────────────────────────────────────────────┘
```

### 12.2 Context Building Pipeline

```
┌──────────────────────────────────────────────────────────────────┐
│              System + User Context Assembly                        │
│                                                                  │
│  ┌──────────────────────┐                                        │
│  │  getSystemContext()   │                                        │
│  │  (memoized)           │                                        │
│  │                       │                                        │
│  │  ├── Git snapshot:    │                                        │
│  │  │   branch, status,  │                                        │
│  │  │   recent commits   │                                        │
│  │  │   (max ~2k chars)  │                                        │
│  │  │                    │                                        │
│  │  └── Cache breaker    │                                        │
│  │      (feature gated)  │                                        │
│  └──────────┬────────────┘                                        │
│             │                                                     │
│  ┌──────────▼────────────┐                                        │
│  │  getUserContext()      │                                        │
│  │  (memoized)            │                                        │
│  │                        │                                        │
│  │  ├── CLAUDE.md files:  │                                        │
│  │  │   project root,     │                                        │
│  │  │   parent dirs,      │                                        │
│  │  │   user home          │                                        │
│  │  │                     │                                        │
│  │  ├── Memory files       │                                        │
│  │  │                     │                                        │
│  │  └── currentDate        │                                        │
│  └──────────┬─────────────┘                                        │
│             │                                                     │
│  ┌──────────▼─────────────┐                                        │
│  │  prependUserContext()   │                                        │
│  │                         │                                        │
│  │  Wraps in XML:          │                                        │
│  │  <system-reminder>      │                                        │
│  │    ...key-value pairs   │                                        │
│  │  </system-reminder>     │                                        │
│  └──────────┬──────────────┘                                        │
│             │                                                     │
│  ┌──────────▼──────────────┐                                        │
│  │  System Prompt Assembly  │                                        │
│  │                          │                                        │
│  │  fetchSystemPromptParts()│                                        │
│  │  + tool definitions      │                                        │
│  │  + MCP tool schemas      │                                        │
│  │  + custom prompts        │                                        │
│  │  + coordinator prompt    │                                        │
│  │                          │                                        │
│  │  → asSystemPrompt([...]) │                                        │
│  └──────────────────────────┘                                        │
└──────────────────────────────────────────────────────────────────┘
```

### 12.3 Telemetry & Observability

```
┌──────────────────────────────────────────────────────────────────┐
│                  OpenTelemetry Pipeline                            │
│                                                                  │
│  Application Code                                                │
│       │                                                          │
│  ┌────▼──────────────────────────────┐                           │
│  │  @opentelemetry/api                │                           │
│  │  ├── Tracer (spans for queries)   │                           │
│  │  ├── Meter (tool usage counters)  │                           │
│  │  └── Logger (structured logs)     │                           │
│  └────┬──────────────────────────────┘                           │
│       │                                                          │
│  ┌────▼──────────────────────────────┐                           │
│  │  SDK Exporters                     │                           │
│  │  ├── sdk-trace-base               │                           │
│  │  ├── sdk-metrics                  │                           │
│  │  └── sdk-logs                     │                           │
│  └────┬──────────────────────────────┘                           │
│       │                                                          │
│       ▼                                                          │
│  Analytics backends (GrowthBook, Datadog, etc.)                  │
└──────────────────────────────────────────────────────────────────┘
```

---

## Appendix A: File Structure Quick Reference

```
src/
├── entrypoints/
│   ├── cli.tsx          # Process entry point (fast-path bootstrap)
│   ├── init.ts          # Full initialization (trust, telemetry, policy)
│   ├── mcp.ts           # MCP server mode entry
│   └── sdk/             # SDK types and schemas
│
├── main.tsx             # Commander CLI definition (~4600 lines)
├── query.ts             # Core agent loop (async generator state machine)
├── QueryEngine.ts       # SDK/headless wrapper for query()
├── Tool.ts              # Tool interface + ToolUseContext contract
├── Task.ts              # Task type definitions + lifecycle
├── tools.ts             # Tool registration + assembly
├── context.ts           # Git/CLAUDE.md context builder
│
├── tools/               # 38+ tool implementations
│   ├── AgentTool/       #   Sub-agent spawning
│   ├── BashTool/        #   Shell command execution
│   ├── FileReadTool/    #   File reading
│   ├── FileWriteTool/   #   File creation/writing
│   ├── FileEditTool/    #   Surgical text replacement
│   ├── GlobTool/        #   File pattern matching
│   ├── GrepTool/        #   Content search (ripgrep)
│   ├── MCPTool/         #   MCP tool proxy
│   ├── WebSearchTool/   #   Web search
│   ├── WebFetchTool/    #   URL content fetch
│   └── ...
│
├── tasks/               # Task type implementations
│   ├── LocalAgentTask/  #   In-process sub-agent
│   ├── LocalShellTask/  #   Shell command task
│   ├── RemoteAgentTask/ #   Remote/cloud agent
│   ├── InProcessTeammateTask/  # Same-process teammate
│   └── DreamTask/       #   Auto-dream background
│
├── services/            # Core service layer
│   ├── api/             #   Anthropic API (stream, retry, multi-provider)
│   ├── mcp/             #   MCP protocol (4 transports, OAuth)
│   ├── compact/         #   Context compaction engine
│   ├── lsp/             #   Language Server Protocol
│   ├── analytics/       #   GrowthBook + telemetry
│   └── oauth/           #   OAuth2 PKCE
│
├── components/          # Terminal UI (~389 files)
│   ├── design-system/   #   Pane, Dialog, Tabs, Theme
│   ├── messages/        #   Message type renderers
│   ├── PromptInput/     #   Multi-mode input widget
│   ├── permissions/     #   Permission dialogs
│   └── mcp/             #   MCP UI components
│
├── state/               # Flux-like store
│   ├── AppState.tsx     #   Provider + React hooks
│   ├── AppStateStore.ts #   State shape definition
│   └── store.ts         #   createStore implementation
│
├── utils/               # ~565 utility files
│   ├── permissions/     #   Permission pipeline
│   ├── settings/        #   Multi-source settings merge
│   ├── hooks/           #   Hook system (pre/post tool)
│   ├── plugins/         #   Plugin loading + cache
│   ├── skills/          #   Skill hot-reload
│   ├── swarm/           #   Multi-agent backends
│   ├── model/           #   Model management
│   ├── telemetry/       #   OTel instrumentation
│   └── git/             #   Git operations
│
├── commands/            # 90+ slash commands
├── coordinator/         # Coordinator mode
├── bridge/              # Remote REPL bridge
├── ink/                 # Custom terminal renderer
├── screens/             # Top-level route screens
└── plugins/             # Built-in plugin registry
```

---

## Appendix B: Key Data Flow Sequence

```
User types message
       │
       ▼
processUserInput()
  ├── Parse slash commands (/compact, /mcp, etc.)
  ├── Extract @-references (files, URLs)
  ├── Handle attachments (images, PDFs)
  └── Build initial messages
       │
       ▼
query() starts
       │
       ▼
[PREPARE] Build message array
  ├── Compact boundary filter
  ├── Tool result budget enforcement
  ├── Microcompact (cache optimization)
  └── Autocompact (if token threshold exceeded)
       │
       ▼
[CALL] API request with streaming
  ├── System prompt (skills, tools, context)
  ├── Conversation history
  └── Tool definitions
       │
       ▼
[STREAM] Process response chunks
  ├── Text content → yield to UI/SDK
  ├── Thinking blocks → yield
  └── tool_use blocks → queue for execution
       │
       ▼
[TOOLS] Execute tool calls
  ├── Permission check (rules → mode → classifier)
  ├── tool.call() with ToolUseContext
  ├── Hook execution (pre/post)
  └── Result → append to messages
       │
       ▼
[DECIDE] Continue or terminate?
  ├── Has tool results → continue (next turn)
  ├── end_turn stop reason → terminal (completed)
  ├── max_turns reached → terminal
  └── Error recovery → compact/retry/fallback
       │
       ▼
Return to user (UI renders / SDK yields result)
```

---

*Generated from source analysis of claude-code v1.0.0-dev (~1902 source files)*
