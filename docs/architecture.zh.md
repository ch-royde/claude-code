# Claude Code — 架构与 Agent 逻辑（中文版）

> Claude Code（Anthropic 的 AI 编程助手 CLI）的架构说明。涵盖系统设计、Agent 循环、多 Agent 编排及主要子系统。  
> 英文版见 [architecture.md](./architecture.md)。

---

## 目录

1. [高层概览](#1-高层概览)
2. [系统架构线框图](#2-系统架构线框图)
3. [启动与入口](#3-启动与入口)
4. [核心 Agent 循环](#4-核心-agent-循环)
5. [工具系统](#5-工具系统)
6. [任务系统与多 Agent 编排](#6-任务系统与多-agent-编排)
7. [服务层](#7-服务层)
8. [权限系统](#8-权限系统)
9. [终端 UI（自定义 Ink）](#9-终端-ui自定义-ink)
10. [状态管理](#10-状态管理)
11. [设置、配置与插件](#11-设置配置与插件)
12. [基础设施与工具函数](#12-基础设施与工具函数)
13. [Prompt Cache 导向的架构设计](#13-prompt-cache-导向的架构设计)

---

## 1. 高层概览

### 技术栈

| 层次 | 技术 |
|------|------|
| 语言 | TypeScript（约 1902 个源文件） |
| 运行时 / 打包 | **Bun**（`bun:bundle` 特性开关、`MACRO.VERSION` 构建期内联） |
| 终端 UI | **React + 定制 Ink**（内置 reconciler + Yoga 布局） |
| CLI 框架 | `@commander-js/extra-typings` |
| AI SDK | `@anthropic-ai/sdk`、`@anthropic-ai/claude-agent-sdk` |
| MCP 协议 | `@modelcontextprotocol/sdk`（stdio / SSE / HTTP / WS 传输） |
| 可观测性 | `@opentelemetry/api`（链路 / 指标 / 日志） |
| Schema | `zod/v4` |

### 核心设计原则

- **异步生成器管线**：整条对话循环是一个不断 `yield` 流式事件的 `AsyncGenerator`。
- **类 Flux 状态**：单一 store，`getState` / `setState(updater)` + 订阅模式。
- **工具策略模式**：每个工具是实现 `Tool<I,O,P>` 的独立模块。
- **特性开关 DCE**：Bun 的 `feature()` 宏在编译期剔除死代码。
- **协议解耦**：TUI（Ink）与无头 / SDK（NDJSON）共用领域逻辑、不同外壳。

---

## 2. 系统架构线框图

> 下图各层英文标签含义：**ENTRY** = 入口；**CORE AGENT** = 核心 Agent；**TOOL** = 工具；**TASK** = 任务；**SERVICES** = 服务；**MULTI-AGENT** = 多 Agent；**CROSS-CUTTING** = 横切关注点；**PRESENTATION** = 表现层。

### 2.1 顶层架构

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

### 2.2 模块依赖关系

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
                  │   query()   │◄──── 状态机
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

## 3. 启动与入口

### 3.1 启动流程

```
┌──────────────────────────────────────────────────────────────────┐
│                     cli.tsx  (进程入口)                            │
│                                                                  │
│  1. 快速路径：--version → 打印并退出（零 import）                  │
│  2. 加载 startupProfiler                                         │
│  3. 特性开关控制的快速路径：                                       │
│     ├── dump-system-prompt                                       │
│     ├── chrome MCP                                               │
│     ├── daemon-worker / bridge / daemon                          │
│     ├── 后台会话                                                  │
│     ├── template jobs                                            │
│     ├── environment-runner / self-hosted-runner                  │
│     └── tmux+worktree / --bare                                   │
│  4. startCapturingEarlyInput()                                   │
│  5. 动态 import → main.tsx                                       │
│  6. await cliMain()                                              │
└──────────────────────────┬───────────────────────────────────────┘
                           │
┌──────────────────────────▼───────────────────────────────────────┐
│                     main.tsx  (CLI 定义)                          │
│                                                                  │
│  1. 副作用：profileCheckpoint、MDM 预取、钥匙串                     │
│  2. Commander 程序定义（90+ 子命令）                             │
│  3. init() → 信任弹窗、遥测、策略、设置                          │
│  4. processUserInput → 斜杠命令、附件、@ 引用                    │
│  5. launchRepl()（交互）或 print 模式（管道）                     │
└──────────────────────────────────────────────────────────────────┘
```

### 3.2 入口对照表

| 入口 | 模式 | 输出 |
|------|------|------|
| `cli.tsx → main.tsx` | 交互式 REPL | 终端 UI |
| `cli.tsx → main.tsx -p` | Print / 管道 | 标准输出流 |
| `QueryEngine` | SDK / 无头 | NDJSON 事件 |
| `entrypoints/mcp.ts` | MCP 服务端 | JSON-RPC |
| `bridge/` | 远程 REPL | SSE / WebSocket |

---

## 4. 核心 Agent 循环

### 4.1 `query()` — Agent 的核心

Agent 的「大脑」是 `src/query.ts` 中的 `query()`：在 `while(true)` 里实现**状态机**的**异步生成器**。

```
┌──────────────────────────────────────────────────────────────────────────┐
│                        query() 状态机                                     │
│                                                                          │
│  ┌─────────────────┐                                                    │
│  │  PREPARE Phase  │  准备阶段                                           │
│  │                  │                                                    │
│  │  1. getMessagesAfterCompactBoundary()                                │
│  │  2. applyToolResultBudget()                                          │
│  │  3. snipCompactIfNeeded() [可选]                                    │
│  │  4. microcompact() [cache edit 固定]                                │
│  │  5. applyCollapsesIfNeeded() [context collapse]                       │
│  │  6. appendSystemContext()                                            │
│  │  7. autocompact() [超阈值时]                                          │
│  └────────┬─────────┘                                                    │
│           │                                                              │
│  ┌────────▼─────────┐                                                    │
│  │  CALL MODEL       │  调用模型                                         │
│  │                   │                                                    │
│  │  deps.callModel() → Stream<BetaRawMessageStreamEvent>                │
│  │  ├── 向消费方 yield StreamEvent                                      │
│  │  ├── 累积 tool_use 块                                               │
│  │  └── 处理 content_block_delta（正文、thinking、工具入参）             │
│  └────────┬──────────┘                                                    │
│           │                                                              │
│  ┌────────▼──────────┐                                                    │
│  │  EXECUTE TOOLS    │  执行工具                                          │
│  │                    │                                                    │
│  │  A: StreamingToolExecutor（流式期间并行）                              │
│  │  B: runTools()（流结束后）                                            │
│  │                                                                      │
│  │  每个 tool_use：                                                      │
│  │    ├── hasPermissionsToUseTool() → allow/deny/ask                   │
│  │    ├── tool.call(input, context) → ToolResult                       │
│  │    ├── yield user 消息（tool_result）                                │
│  │    └── 合并 newContext 到 toolUseContext                             │
│  └────────┬──────────┘                                                    │
│           │                                                              │
│  ┌────────▼──────────┐                                                    │
│  │  TRANSITION       │     ┌──────────────────────────┐                 │
│  │                   │     │  终止原因（示例）         │                 │
│  │  needsFollowUp?───┼─否─│ completed, aborted,      │                 │
│  │       │           │     │ max_turns, model_error,  │                 │
│  │      是           │     │ hook_stopped, ...        │                 │
│  │       │           │     └──────────────────────────┘                 │
│  │       ▼           │                                                  │
│  │  state.transition │                                                  │
│  │  = 'next_turn'    │                                                  │
│  │       │           │                                                  │
│  │       ▼           │                                                  │
│  │  continue ────────┼──────────────► (回到 PREPARE)                     │
│  └────────────────────┘                                                  │
│                                                                          │
│  恢复路径：                                                               │
│  ├── 413 溢出 → reactiveCompact → 重试                                   │
│  ├── max_output_tokens → 提升 limit → 恢复消息                           │
│  ├── FallbackTriggeredError → 换模型 → 重试                              │
│  └── hook_stopped → 排空 pending → 终止                                  │
└──────────────────────────────────────────────────────────────────────────┘
```

### 4.2 循环内主要状态变量

| 变量 | 作用 |
|------|------|
| `messages` | 完整对话历史（可变数组） |
| `toolUseContext` | 工具执行注入上下文 |
| `autoCompactTracking` | Token、compact 边界、轮次计数 |
| `maxOutputTokensRecoveryCount` | 截断回复的恢复次数 |
| `hasAttemptedReactiveCompact` | 防止 reactive compact 死循环 |
| `transition` | 上一轮迁移原因（调试/守卫） |
| `turnCount` | 当前 query 内轮次 |
| `stopHookActive` | stop hook 是否阻塞中 |

### 4.3 QueryEngine 与交互式 REPL

```
┌─────────────────────────────┐     ┌──────────────────────────────┐
│      交互式 REPL             │     │       QueryEngine (SDK)       │
│                              │     │                              │
│  processUserInput            │     │  processUserInput            │
│       │                      │     │       │                      │
│  launchRepl()                │     │  submitMessage()             │
│       │                      │     │       │                      │
│  REPL 界面 (Ink)             │     │  for await (query(...))      │
│       │                      │     │       │                      │
│  for await (query(...))      │     │  normalizeMessage → yield    │
│       │                      │     │       │                      │
│  终端 UI 渲染                │     │  SDK 事件类型：              │
│  (消息、工具、权限弹窗)       │     │  - stream_event              │
│                              │     │  - compact_boundary          │
│  setToolJSX ← React 节点     │     │  - result（成功/错误）       │
│  isNonInteractive = false    │     │  - tool_use_summary          │
│                              │     │  isNonInteractive = true     │
└─────────────────────────────┘     └──────────────────────────────┘
```

---

## 5. 工具系统

### 5.1 Tool 接口结构

```
┌──────────────────────────────────────────────────────────────────┐
│                   Tool<Input, Output, Progress>                   │
│                                                                  │
│  ┌──────────────┐  ┌───────────────────┐  ┌───────────────────┐ │
│  │ 标识          │  │ Schema / 类型      │  │ 运行时             │ │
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
│  │ UI 渲染                   │  │ 权限 / 自动分类              │  │
│  │                           │  │                             │  │
│  │ renderToolUseMessage()    │  │ toAutoClassifierInput()     │  │
│  │ renderResultMessage()     │  │ backfillObservableInput()   │  │
│  │ renderToolUseInputDetail()│  │ userFacingName()            │  │
│  └──────────────────────────┘  └─────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────┘
```

### 5.2 内置工具目录（38+）

```
┌──────────────────────────────────────────────────────────────────────────┐
│                          Built-in Tools                                   │
│                                                                          │
│  ┌─ Agent & Task ──────────────────────────────────────────────────────┐│
│  │  AgentTool        — 拉起子 Agent（fork / async / coordinator）    ││
│  │  TaskStopTool     — 停止运行中任务                                  ││
│  │  SendMessageTool  — 向运行中的 Agent 发消息                         ││
│  │  TodoWriteTool    — 结构化 TODO                                    ││
│  └─────────────────────────────────────────────────────────────────────┘│
│                                                                          │
│  ┌─ Shell & System ────────────────────────────────────────────────────┐│
│  │  BashTool         — 执行 shell                                     ││
│  │  PowerShellTool   — Windows PowerShell                             ││
│  │  ScheduleCronTool — 周期任务调度                                   ││
│  └─────────────────────────────────────────────────────────────────────┘│
│                                                                          │
│  ┌─ File Operations ───────────────────────────────────────────────────┐│
│  │  FileReadTool     — 读文件（支持行范围）                            ││
│  │  FileWriteTool    — 写/建文件                                       ││
│  │  FileEditTool     — 精确字符串替换                                  ││
│  │  GlobTool         — 按模式找文件                                   ││
│  │  GrepTool         — 内容搜索（ripgrep）                             ││
│  │  NotebookEditTool — 编辑 Jupyter notebook                         ││
│  └─────────────────────────────────────────────────────────────────────┘│
│                                                                          │
│  ┌─ Web & Network ─────────────────────────────────────────────────────┐│
│  │  WebSearchTool    — 联网搜索                                       ││
│  │  WebFetchTool     — 抓取 URL 内容                                  ││
│  └─────────────────────────────────────────────────────────────────────┘│
│                                                                          │
│  ┌─ MCP (Model Context Protocol) ──────────────────────────────────────┐│
│  │  MCPTool          — 调用 MCP 工具（动态注册）                       ││
│  │  ListMcpResources — 列出 MCP 资源                                  ││
│  │  ReadMcpResource  — 读取 MCP 资源                                   ││
│  └─────────────────────────────────────────────────────────────────────┘│
│                                                                          │
│  ┌─ Special / Internal ────────────────────────────────────────────────┐│
│  │  LSPTool          — LSP 查询                                       ││
│  │  SkillTool        — 加载/执行 Skill                                ││
│  │  WorkflowTool     — 工作流执行                                      ││
│  │  EnterWorktreeTool— Git worktree 隔离                              ││
│  │  SyntheticOutputTool — 结构化输出                                  ││
│  └─────────────────────────────────────────────────────────────────────┘│
└──────────────────────────────────────────────────────────────────────────┘
```

### 5.3 注册与合并

```
getAllBaseTools()                    getTools(permissionContext)
      │                                      │
      │  [全部 38+ 工具实例]                  │  按以下过滤：
      │                                      │  ├── SIMPLE 模式 → [Bash, Read, Edit]
      ▼                                      │  ├── filterToolsByDenyRules
assembleToolPool()                           │  ├── REPL_ONLY_TOOLS
      │                                      │  └── isEnabled()
      │  排序 + uniqBy('name')               │
      │  （内置同名覆盖 MCP）                 ▼
      ▼                                 最终发给模型的工具列表
  [内置] ++ [MCP 工具]
```

---

## 6. 任务系统与多 Agent 编排

### 6.1 任务类型层次

```
┌──────────────────────────────────────────────────────────────────────┐
│                         TaskType 联合类型                               │
│                                                                      │
│  ┌──────────────┐  ┌──────────────┐  ┌───────────────────────────┐ │
│  │ local_bash   │  │ local_agent  │  │ in_process_teammate      │ │
│  │              │  │              │  │                           │ │
│  │ Shell 命令    │  │ 子 Agent     │  │ 同进程队友                │ │
│  │ 执行          │  │ 独立 query() │  │ 共享基础设施、上下文隔离   │ │
│  └──────────────┘  └──────────────┘  └───────────────────────────┘ │
│                                                                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐             │
│  │ remote_agent │  │ dream        │  │ local_workflow│             │
│  │              │  │              │  │              │             │
│  │ 远程/云服务   │  │ Auto-dream   │  │ 工作流执行   │             │
│  │ 会话          │  │ 后台         │  │              │             │
│  └──────────────┘  └──────────────┘  └──────────────┘             │
│                                                                      │
│  生命周期：pending → running → completed | failed | killed            │
└──────────────────────────────────────────────────────────────────────┘
```

### 6.2 Agent 工具：`AgentTool.call()` 决策树

```
┌──────────────────────────────────────────────────────────────────────────┐
│                    AgentTool.call() 决策树                                │
│                                                                          │
│  输入：{ prompt, subagent_type?, run_in_background?, ... }                │
│                                                                          │
│  ┌─────────────────────────────┐                                        │
│  │ Coordinator 模式是否开启？   │                                        │
│  └─────────┬──────────┬────────┘                                        │
│           是           否                                                 │
│            │           │                                                 │
│            ▼           ▼                                                 │
│  ┌─────────────┐  ┌──────────────────────┐                              │
│  │ 异步 Agent   │  │ Swarm 是否开启？     │                              │
│  │（始终后台）   │  └──────┬───────┬───────┘                              │
│  └─────────────┘         是      否                                      │
│                          ▼       ▼                                       │
│              ┌────────────┐  ┌──────────────────────────┐               │
│              │spawnTeammate│  │ Fork 实验是否开启？       │               │
│              │(窗格或      │  └──────┬──────────┬───────┘               │
│              │ in-process) │        是          否                       │
│              └────────────┘         │           │                        │
│                                     ▼           ▼                        │
│                         ┌────────────┐  ┌─────────────────┐             │
│                         │Fork 子 Agent│  │run_in_background?│            │
│                         │（同进程、    │  └──────┬────┬─────┘            │
│                         │ fork 消息） │        是   否                   │
│                         └────────────┘         │     │                   │
│                                                ▼     ▼                   │
│                                    ┌──────────┐ ┌──────────┐            │
│                                    │ 异步     │ │ 同步     │            │
│                                    │ Agent    │ │ Agent    │            │
│                                    │(注册+通知)│ │(注册+等待)│            │
│                                    └──────────┘ └──────────┘            │
└──────────────────────────────────────────────────────────────────────────┘
```

### 6.3 父子 Agent 通信

```
┌───────────────────────────────────────────────────────────────────────┐
│                 父 ←→ 子 通信                                          │
│                                                                       │
│  ┌─────────────────┐          ┌──────────────────────┐               │
│  │  父（主会话）    │          │   子（sub-agent）     │               │
│  │                  │          │                      │               │
│  │  ┌────────────┐ │  Send    │  ┌────────────────┐ │               │
│  │  │SendMessage │─┼──Message──►  │pendingMessages │ │               │
│  │  │Tool        │ │          │  │ 队列           │ │               │
│  │  └────────────┘ │          │  └───────┬────────┘ │               │
│  │                  │          │          │          │               │
│  │                  │          │ drainPendingMsgs()  │               │
│  │                  │          │          │          │               │
│  │                  │          │  ┌───────▼────────┐ │               │
│  │                  │  Notify  │  │  query() 循环   │ │               │
│  │  ┌────────────┐ │◄─(XML)───┼──│  执行工具、结果  │ │               │
│  │  │ <task-     │ │          │  └────────────────┘ │               │
│  │  │notification>│          │                      │               │
│  │  └────────────┘ │          │  Transcript：侧链  │               │
│  │  呈现为 user     │          │  磁盘文件          │               │
│  │  消息            │          │                      │               │
│  └─────────────────┘          └──────────────────────┘               │
│                                                                       │
│  中止链：parent.abort() → childAbortController.abort()               │
│          （经 createChildAbortController）                           │
└───────────────────────────────────────────────────────────────────────┘
```

### 6.4 Coordinator 模式 vs Swarm

```
┌─────────────────────────────────┐  ┌─────────────────────────────────┐
│        COORDINATOR MODE          │  │          SWARM MODE              │
│        （协调者模式）             │  │        （集群/窗格模式）          │
│                                  │  │                                  │
│  单进程、单主 LLM                 │  │  多进程或多线程                  │
│                                  │  │                                  │
│  ┌──────────────────────────┐   │  │  ┌──────────────────────────┐  │
│  │   主 LLM（协调者）        │   │  │  │    Leader 进程            │  │
│  │                           │   │  │  │                           │  │
│  │  系统提示约定：            │   │  │  │  拉起队友方式：            │  │
│  │  - 编排角色                │   │  │  │  ├── tmux 窗格             │  │
│  │  - 并行启动 Agent          │   │  │  │  ├── iTerm 窗格            │  │
│  │  - SendMessage 续聊        │   │  │  │  └── in-process 线程       │  │
│  │  - XML 通知                │   │  │  │                           │  │
│  └────────────┬──────────────┘   │  │  └────────────┬──────────────┘  │
│                                    │               │                  │
│        ┌──────┼──────┐           │  │        ┌──────┼──────┐          │
│        ▼      ▼      ▼           │  │        ▼      ▼      ▼          │
│    ┌──────┐┌──────┐┌──────┐     │  │   ┌──────┐┌──────┐┌──────┐     │
│    │Worker││Worker││Worker│     │  │   │队友  ││队友  ││队友  │     │
│    │ (LA) ││ (LA) ││ (LA) │     │  │   │(pane)││(pane)││(proc)│     │
│    └──────┘└──────┘└──────┘     │  │   └──────┘└──────┘└──────┘     │
│                                  │  │                                  │
│  通信：                          │  │  通信：                          │
│  - XML <task-notification>       │  │  - Mailbox（文件系统）           │
│  - pendingMessages 队列           │  │  - 团队文件                      │
│  - 共享 AppState.tasks          │  │  - SendMessage 工具              │
│                                  │  │  - 共享文件系统                  │
│  优点：单上下文、成本较低         │  │  优点：真并行、终端可见         │
│  缺点：执行偏串行                 │  │  缺点：环境依赖更重             │
└─────────────────────────────────┘  └─────────────────────────────────┘
```

---

## 7. 服务层

### 7.1 API 客户端

- `getAnthropicClient()` 按环境选择直连 / Bedrock / Vertex / Foundry。  
- **流式**：使用原始 stream，避免 `BetaMessageStream` 对 `input_json_delta` 的 O(n²) 解析。  
- **`withRetry`**：`AsyncGenerator`，等待期间可 yield `SystemAPIErrorMessage`；处理 401/429/529、连接重置、上下文相关 400 等。

### 7.2 MCP 多传输

- `stdio` / `SSE` / `HTTP`（Streamable）/ `WebSocket`；另有 `claudeai-proxy`、`SdkControlTransport`、`LinkedTransportPair`（同进程 Chrome / Computer Use）。  
- 统一接入 `@modelcontextprotocol/sdk` 的 `Client`：`listTools` / `callTool` / `listResources` 等。

### 7.3 上下文压缩

- `autoCompact()` 判断 token 阈值与连续失败上限。  
- `compactConversation()`：去图、前后 compact hook、按轮次分组、流式生成摘要、插入 `compact_boundary`、会话记忆可选步骤。  
- 相关：**microCompact**（缓存钉选）、**reactiveCompact**（413）、**contextCollapse**（无模型调用折叠）。

---

## 8. 权限系统

### 8.1 决策管线（三阶段）

1. **规则与工具检查**：全局 deny/ask、`tool.checkPermissions`、安全类 ask（多模式下不可被 bypass 掩盖）。  
2. **模式解析**：`bypassPermissions` / plan → ALLOW；始终允许规则；`passthrough` → 转为 ASK。  
3. **按模式**：交互式弹窗；auto + 分类器；`dontAsk`/无 UI 时 ASK→DENY，可由 PermissionRequest hook 覆盖。

### 8.2 权限模式

| 模式 | 行为 |
|------|------|
| `default` | 风险操作询问用户 |
| `bypassPermissions` | 全部放行（如 `--dangerously-skip-permissions`） |
| `plan` | 偏只读；写操作拦截；读可走 bypass |
| `auto` | 分类器自动放行「安全」操作 |
| `dontAsk` | ASK 视为 DENY（无头/SDK） |

---

## 9. 终端 UI（自定义 Ink）

### 9.1 渲染管线

React 组件 → **定制 Ink reconciler** → 虚拟 DOM（`ink-box` / `ink-text`）→ **Yoga** 布局 → ANSI / chalk / 光标 → `stdout`。

### 9.2 组件层级（概要）

`App`（FpsMetrics / Stats / **AppStateProvider**）→ `REPL` → 消息列表、**PromptInput**（vim、@、斜杠、语音）、**PermissionRequest**、MCP **ElicitationDialog**、成本与空闲对话框、全局快捷键、通知等；设计系统含 Pane、Dialog、Tabs、Theme。

---

## 10. 状态管理

`createStore(initialState, onChange)` → `Store<AppState>`：`getState` / `setState`（`Object.is` 短路）/ `subscribe`；React 通过 **useSyncExternalStore** 的 `useAppState(selector)`；工具通过 **`ToolUseContext.getAppState` / `setAppState`**。

---

## 11. 设置、配置与插件

### 11.1 设置合并优先级（从低到高）

内置默认 → 用户 `~/.claude/settings.json` → 项目 `.claude/settings.json` → 本地 `.claude/settings.local.json` → MDM / 企业策略 → GrowthBook → CLI 参数 → 环境变量。合并结果进入 **`AppState.settings`**。

### 11.2 插件与 Skill

- **插件**：bundled + 市场 + 用户目录；扫描、LRU 缓存、chokidar 热更新；可向工具池增工具、注册斜杠命令与 hook。  
- **Skill**：`SKILL.md` 元数据、热更新；注入系统提示；`SkillTool` 按需加载；`mcpSkillBuilders` 等。

---

## 12. 基础设施与工具函数

### 12.1 Hook

配置来自 settings + 会话内 FunctionHook；事件含 PreToolUse、PostToolUse、Pre/PostCompact、PermissionRequest、PostSampling、Stop 等；执行子进程 / 函数 / HTTP；产出 **HookExecutionEvent** 给 SDK / UI。

### 12.2 上下文拼装

- **`getSystemContext`**（memo）：Git 快照（分支、status、近期提交等，约 2k 字符上限）、可选 cache breaker。  
- **`getUserContext`**（memo）：`CLAUDE.md`、memory 文件、`currentDate`。  
- **`prependUserContext`**：包进 `<system-reminder>` 形式的 meta user 消息。  
- 与 **`fetchSystemPromptParts`**、工具与 MCP schema、协调者提示等拼成最终 system prompt。

### 12.3 遥测

`@opentelemetry/api`：Tracer / Meter / Logger → SDK exporter → GrowthBook、Datadog 等后端。

---

## 附录 A：目录速查（与英文版一致）

```
src/
├── entrypoints/     # cli.tsx、mcp.ts、init、sdk/
├── main.tsx         # Commander，大量子命令
├── query.ts         # 核心 Agent 循环
├── QueryEngine.ts   # SDK 封装
├── Tool.ts、Task.ts、tools.ts、context.ts
├── tools/、tasks/、services/、components/、state/、utils/
├── commands/、coordinator/、bridge/、ink/、screens/、plugins/
```

各子目录职责与英文版 **Appendix A** 注释相同；此处仅列骨架，详细英文注释见 [architecture.md](./architecture.md#appendix-a-file-structure-quick-reference)。

---

## 附录 B：主数据流（中文）

1. 用户输入 → **`processUserInput`**（斜杠命令、@ 引用、附件）  
2. 进入 **`query()`**：准备消息（边界、工具结果预算、micro/auto compact）  
3. **流式调用模型** → 正文 / thinking / `tool_use`  
4. **执行工具**（权限 → `tool.call` → hook）→ 写回消息  
5. **决策**：下一轮的 `continue` 或终止（完成 / 中止 / 达 `max_turns` / 错误恢复）  
6. UI 渲染或 SDK **`result`**

---

## 13. Prompt Cache 导向的架构设计

> Claude Code 的架构围绕 **Anthropic Prompt Cache** 做了深度优化——每一轮 API 调用中，system prompt、tool schema 和消息前缀如果与上一轮一致，就可以命中服务端 KV 缓存，大幅节省 token 费用和首字延迟。以下梳理整个缓存策略从"最高层设计决策"到"最底层字段注入"的完整链路。  
> **概念 FAQ**（`cache_edits` 是否模型自带、完整上下文是否仍上传、其他模型能否支持）：见 [prompt-cache-editing.zh.md](./prompt-cache-editing.zh.md)。

### 13.1 设计目标与核心约束

```
┌───────────────────────────────────────────────────────────────────────┐
│              Prompt Cache — 设计目标                                    │
│                                                                       │
│  1. 最大化 cache_read_input_tokens（缓存命中）                          │
│  2. 最小化 cache_creation_input_tokens（缓存写入 = 冷启动代价）          │
│  3. 轮次间稳定（turn-to-turn stability）：                             │
│     ├── system prompt 块    → 保持相同内容 & 相同 cache_control          │
│     ├── tool schemas         → 保持相同顺序 & 相同内容                   │
│     ├── messages prefix      → 只追加、不改中间                          │
│     └── beta headers / model → 会话内锁定（latch）                      │
│                                                                       │
│  ⚠ 任何上述内容的变化 → 服务端重新计算 hash → cache miss                  │
│     → 本轮完整 cache_creation（约 5 万+ tokens 写入代价）                 │
└───────────────────────────────────────────────────────────────────────┘
```

Anthropic API 的 prompt cache 以 **前缀匹配** 为基础：请求的 `system` + `tools` + `messages` 拼成一个字节序列，如果这个序列的前缀与服务端已缓存的 KV 页一致，则命中缓存。任何中间位置的改变都会截断命中长度。

### 13.2 四层缓存架构总览

```
┌──────────────────────────────────────────────────────────────────────────┐
│                  Prompt Cache 四层缓存架构                                 │
│                                                                          │
│  Layer 1 ─ System Prompt 缓存                                            │
│  ┌────────────────────────────────────────────────────────────────┐      │
│  │  Attribution Header (无 cache_control)                         │      │
│  │  ┌───────────────────────────────────────────────────┐        │      │
│  │  │  Static Prefix (cacheScope='global')              │ ← 全局  │      │
│  │  │  intro + system + coding + actions + tools + style │  共享   │      │
│  │  └───────────────────────────────────────────────────┘        │      │
│  │  __SYSTEM_PROMPT_DYNAMIC_BOUNDARY__                           │      │
│  │  ┌───────────────────────────────────────────────────┐        │      │
│  │  │  Dynamic Suffix (无 cache_control)                │ ← 每会话 │      │
│  │  │  MCP instructions, project memory, CLAUDE.md ...  │  不同   │      │
│  │  └───────────────────────────────────────────────────┘        │      │
│  └────────────────────────────────────────────────────────────────┘      │
│                                                                          │
│  Layer 2 ─ Tool Schema 缓存                                              │
│  ┌────────────────────────────────────────────────────────────────┐      │
│  │  内置 38+ 工具 (固定顺序 & 内容) → cache 命中                   │      │
│  │  MCP 工具 (动态注册)            → 追加在末尾，降低 churn         │      │
│  │  Advisor / Server 工具           → 追加在 toolSchemas 之后       │      │
│  │  defer_loading 工具              → 不计入 cache key             │      │
│  └────────────────────────────────────────────────────────────────┘      │
│                                                                          │
│  Layer 3 ─ Messages 缓存 (前缀追加)                                      │
│  ┌────────────────────────────────────────────────────────────────┐      │
│  │  msg[0] msg[1] ... msg[N-1] ← 只在最后一条消息加 cache_control  │      │
│  │  每个 tool_result 块        ← 加 cache_reference (用于 editing) │      │
│  └────────────────────────────────────────────────────────────────┘      │
│                                                                          │
│  Layer 4 ─ Cache Editing (Cached Microcompact)                           │
│  ┌────────────────────────────────────────────────────────────────┐      │
│  │  cache_edits: [{ type: 'delete', cache_reference: '...' }]    │      │
│  │  在不破坏缓存前缀的情况下，删除旧 tool_result 的 KV 内容         │      │
│  └────────────────────────────────────────────────────────────────┘      │
└──────────────────────────────────────────────────────────────────────────┘
```

### 13.3 Layer 1：System Prompt 的分层缓存

#### 13.3.1 `systemPromptSection` 记忆化机制

文件 `src/constants/systemPromptSections.ts` 提供了两种 system prompt section 工厂：

| 工厂函数 | 行为 | 缓存影响 |
|----------|------|----------|
| `systemPromptSection(name, compute)` | **记忆化**：计算一次后缓存，直到 `/clear` 或 `/compact` 才清除 | 不会破坏 cache |
| `DANGEROUS_uncachedSystemPromptSection(name, compute, reason)` | **每轮重算**：值变化时 **直接破坏 cache**，必须附带 reason | 会破坏 cache |

设计原则：所有可变内容（MCP 指令、项目 memory、CLAUDE.md、git status 等）用 `systemPromptSection` 包裹，首次计算后锁定到会话结束。需要逐轮更新的极少数场景（如变动频繁的上下文）才用 `DANGEROUS_uncached`。

#### 13.3.2 静态/动态边界标记

`src/constants/prompts.ts` 中通过 `SYSTEM_PROMPT_DYNAMIC_BOUNDARY` 标记，将 system prompt 一分为二：

```
┌─ 静态部分（边界标记之前）────────────────────────────────────┐
│  getSimpleIntroSection()        // 模型人格介绍             │
│  getSimpleSystemSection()       // 系统信息                 │
│  getSimpleDoingTasksSection()   // 编码规范                 │
│  getActionsSection()            // 可执行操作               │
│  getUsingYourToolsSection()     // 工具使用说明             │
│  getSimpleToneAndStyleSection() // 语气风格                 │
│  getOutputEfficiencySection()   // 输出效率                 │
└──────────────────────────────────────────────────────────────┘
  __SYSTEM_PROMPT_DYNAMIC_BOUNDARY__  ← 全局缓存到此为止
┌─ 动态部分（边界标记之后）────────────────────────────────────┐
│  resolvedDynamicSections:                                    │
│  ├── MCP instructions                                       │
│  ├── CLAUDE.md / project memory                             │
│  ├── currentDate / Git status                               │
│  ├── token budget guidance                                  │
│  └── ...其他 session-variant 内容                            │
└──────────────────────────────────────────────────────────────┘
```

#### 13.3.3 `splitSysPromptPrefix` 三级缓存作用域

`src/utils/api.ts` 中的 `splitSysPromptPrefix()` 将上述内容拆成带有 `cacheScope` 标记的 blocks：

| 场景 | Block 拆法 | cacheScope |
|------|-----------|------------|
| **全局模式**（1P，无 MCP 工具） | Attribution → Prefix → Static(global) → Dynamic(null) | 静态部分 `'global'`，跨所有用户共享 |
| **有 MCP 工具** | Attribution → Prefix(org) → Rest(org) | 降级为 `'org'`，因为 MCP 工具名是用户自定义的 |
| **3P 提供商** | Attribution → Prefix(org) → Rest(org) | 始终 `'org'` |

最终 `buildSystemPromptBlocks()` 将每个 block 转为 `TextBlockParam`，附加 `cache_control: { type: 'ephemeral', ttl?, scope? }`。

### 13.4 Layer 2：Tool Schema 的稳定性设计

#### 13.4.1 内容稳定与缓存

`toolToAPISchema()` 使用 **内部缓存**（`Map` 以 tool name 为 key）：对同一个 tool，只计算一次 JSON Schema + description，后续直接复用缓存结果。运行时叠加 `defer_loading` 和 `cache_control` 字段时不修改缓存副本。

#### 13.4.2 追加式排列

```
toolSchemas = [内置工具 38+ (固定)] ++ [MCP 工具 (动态追加)]
extraToolSchemas = [advisor 等 server 工具] ← 追加在最后
allTools = [...toolSchemas, ...extraToolSchemas]
```

- **内置工具固定在前**：保证前缀稳定。
- **MCP 工具追加在后**：MCP server 连接/断开只影响尾部，不破坏内置工具的缓存前缀。
- **Advisor 工具追加在 toolSchemas 之后**：`/advisor` 的开关只 churn 小后缀，不影响已缓存的前缀。
- **defer_loading 工具**：带有 `defer_loading: true` 标记的工具被 API 从 prompt 中剥离，不计入 cache key。

### 13.5 Layer 3：Message 级别的缓存标记

#### 13.5.1 单标记策略

`addCacheBreakpoints()` 在所有消息中 **仅在一个位置** 放置 `cache_control` 标记：

```
┌─────────────────────────────────────────────────────────────────────┐
│  普通请求：  msg[0] msg[1] ... msg[N-1] ← cache_control 在此      │
│  skipCacheWrite：msg[0] ... msg[N-2] ← cache_control   msg[N-1]   │
│                                                                     │
│  原因：Mycro (服务端缓存引擎) 在每个 cache_control 位置创建         │
│  一个 KV 页保护点。两个标记 → 第二标记保护点永不被复用却占内存。     │
│  单标记 → 及时释放无用 local-attention KV 页。                      │
└─────────────────────────────────────────────────────────────────────┘
```

#### 13.5.2 消息内容对 cache 的影响

```
user 消息      → 最后一个内容块加 cache_control
assistant 消息 → 最后一个非 redacted_thinking 块加 cache_control
tool_result    → 加 cache_reference (用于 Layer 4 cache editing)
```

由于消息是 **追加式** 的（每轮只新增消息，不修改历史），服务端可以匹配到前一轮的缓存前缀并续写。

### 13.6 Layer 4：Cache Editing（Cached Microcompact）深度解析

#### 13.6.1 问题的本质：上下文膨胀与缓存的矛盾

随着对话推进，大量的 tool_result 块（`FileRead` 的文件内容、`Bash` 的终端输出、`Grep` 的搜索结果等）累积在消息历史中。一个典型的编码会话 20 轮后，tool_result 可能占据 10 万+ token。这些旧结果对当前推理已无价值，但它们的存在导致：

1. **token 费用膨胀**：每轮都发送全部历史 → 输入 token 持续增长
2. **接近上下文窗口上限**：触发 autoCompact 全量压缩 → 丢失细节

传统的解决方案是 **修改消息内容**——把旧的 tool_result 的 content 替换成占位符（如 `[Old tool result content cleared]`）。但这带来一个致命问题：

```
┌──────────────────────────────────────────────────────────────────────────┐
│  传统 Microcompact 的缓存代价                                             │
│                                                                          │
│  轮次 N：                                                                 │
│  system | tools | msg[0] msg[1] ... msg[19] msg[20]                      │
│  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^                        │
│  这段前缀在服务端有缓存 (假设 80K tokens cache hit)                       │
│                                                                          │
│  轮次 N+1（传统 microcompact 修改了 msg[3] 的 tool_result 内容）：         │
│  system | tools | msg[0] msg[1] msg[2] msg[3*] msg[4] ... msg[21]        │
│  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^  ↑ 内容变了！                       │
│  缓存只能命中到 msg[2]，msg[3] 之后全部 cache miss                        │
│  → ~60K tokens 的缓存写入代价（cache_creation = input_price × 1.25）       │
│                                                                          │
│  核心矛盾：压缩上下文（省 token）vs 保持缓存（省 cache_creation）           │
└──────────────────────────────────────────────────────────────────────────┘
```

#### 13.6.2 Cache Editing API：两个关键原语

Anthropic API 提供了两个协同工作的原语来解决这个矛盾：

**原语 1：`cache_reference`** — 给缓存中的内容块打标签

```json
// 在发送给 API 的 tool_result 块上添加
{
  "type": "tool_result",
  "tool_use_id": "toolu_01ABC123",
  "cache_reference": "toolu_01ABC123",   // ← 标签，值用 tool_use_id
  "content": "file content here..."
}
```

当这个 tool_result 随请求发送并被服务端缓存后，它在 KV cache 中就有了一个可寻址的标签。

**原语 2：`cache_edits`** — 指示服务端删除已缓存的内容

```json
// 插入到 user message 的 content 数组中
{
  "type": "cache_edits",
  "edits": [
    { "type": "delete", "cache_reference": "toolu_01ABC123" },
    { "type": "delete", "cache_reference": "toolu_01DEF456" }
  ]
}
```

服务端收到后：在 KV cache 中定位这些 `cache_reference` 对应的块，删除其 KV 内容。**消息文本本身不变**——客户端发送的 message 内容完全不变，缓存前缀 hash 照常匹配。

```
┌──────────────────────────────────────────────────────────────────────────┐
│  Cache Editing 的效果对比                                                 │
│                                                                          │
│  轮次 N+1（使用 cache editing）：                                         │
│  system | tools | msg[0] msg[1] ... msg[19] msg[20] msg[21]              │
│  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^                    │
│  消息内容完全不变 → 前缀 hash 匹配 → 80K tokens cache hit ✅              │
│                                                                          │
│  同时，msg[3] 中的 tool_result 的 KV 值被服务端删除                       │
│  → 实际参与推理的 token 少了 5K（被删除的 tool_result 大小）              │
│  → API 返回 cache_deleted_input_tokens: 5000                             │
│  → 下一轮的 cache_read_input_tokens 也会相应减少（那段 KV 不存在了）      │
│                                                                          │
│  净效果：保住了缓存命中 + 缩减了上下文 = 两全其美                          │
└──────────────────────────────────────────────────────────────────────────┘
```

#### 13.6.3 完整数据流：从注册到删除的 6 个阶段

```
┌──────────────────────────────────────────────────────────────────────────┐
│         Cache Editing 数据流（跨 3 个文件、6 个阶段）                      │
│                                                                          │
│  ═══ 阶段 1：工具结果注册 (microCompact.ts → cachedMicrocompactPath) ═══  │
│                                                                          │
│  CachedMCState = {                                                       │
│    registeredTools: Set<string>     // 已注册的 tool_use_id 集合          │
│    toolOrder: string[]              // 按注册顺序排列的 tool_use_id       │
│    deletedRefs: Set<string>         // 已发送删除指令的 tool_use_id       │
│    pinnedEdits: PinnedCacheEdits[]  // 已执行的 cache_edits 及其位置      │
│    sentToAPI: boolean               // 这批 tool 是否已被 API 处理        │
│  }                                                                       │
│                                                                          │
│  每轮 query() 的 prepare 阶段调用 microcompactMessages():                │
│    遍历所有消息 → 找到 assistant 消息中 COMPACTABLE_TOOLS 的 tool_use     │
│    → 找到对应 user 消息中的 tool_result                                  │
│    → 如果这个 tool_use_id 还没注册：                                      │
│        registerToolResult(state, tool_use_id)  // 加入 registeredTools    │
│        registerToolMessage(state, groupIds)    // 按 user message 分组    │
│                                                                          │
│  可压缩工具白名单（COMPACTABLE_TOOLS）：                                  │
│  FileRead, Bash, PowerShell, Grep, Glob, WebSearch, WebFetch,            │
│  FileEdit, FileWrite                                                     │
│                                                                          │
│  ═══ 阶段 2：触发判断 (cachedMicrocompact.js → getToolResultsToDelete) ══ │
│                                                                          │
│  GrowthBook 配置：                                                        │
│  ┌────────────────────────────────────────────┐                          │
│  │ triggerThreshold: N  // 累积到 N 个才触发   │                          │
│  │ keepRecent: M        // 保留最近 M 个       │                          │
│  │ supportedModels: []  // 支持此功能的模型    │                          │
│  └────────────────────────────────────────────┘                          │
│                                                                          │
│  if (registeredTools.size > triggerThreshold):                            │
│    toolsToDelete = toolOrder 中最旧的，排除最近 keepRecent 个              │
│                    且排除尚未被 API 处理的（sentToAPI 检查）               │
│                                                                          │
│  ═══ 阶段 3：构造 cache_edits 块 (cachedMicrocompact.js) ═══════════════ │
│                                                                          │
│  createCacheEditsBlock(state, toolsToDelete):                            │
│    → pendingCacheEdits = {                                               │
│        type: 'cache_edits',                                              │
│        edits: toolsToDelete.map(id => ({                                 │
│          type: 'delete',                                                 │
│          cache_reference: id    // tool_use_id 即 cache_reference        │
│        }))                                                               │
│      }                                                                   │
│    → 标记这些 tool_use_id 进入 deletedRefs                               │
│    → 存入模块级 pendingCacheEdits 变量                                    │
│                                                                          │
│  ⚡ 关键：messages 数组原封不动返回，不修改任何消息内容                     │
│                                                                          │
│  ═══ 阶段 4：注入 API 请求 (claude.ts → addCacheBreakpoints) ══════════  │
│                                                                          │
│  4a. 消费 pending edits（只消费一次）:                                     │
│      consumedCacheEdits = consumePendingCacheEdits()                      │
│      consumedPinnedEdits = getPinnedCacheEdits()                         │
│                                                                          │
│  4b. addCacheBreakpoints() 做三件事：                                     │
│                                                                          │
│      ① 标记 tool_result 块 — 给缓存前缀内的 tool_result 加标签            │
│         遍历 cache_control 标记之前的所有 user message:                    │
│         for each tool_result block:                                      │
│           block.cache_reference = block.tool_use_id                      │
│                                                                          │
│      ② 重新插入历史 pinned edits — 保证之前的删除指令持续生效              │
│         for each pinned in pinnedEdits:                                   │
│           找到 result[pinned.userMessageIndex] (user message)             │
│           → insertBlockAfterToolResults(msg.content, pinned.block)        │
│                                                                          │
│      ③ 插入新 cache_edits — 本轮要删除的指令                              │
│         找到最后一个 user message:                                         │
│         → insertBlockAfterToolResults(msg.content, consumedCacheEdits)    │
│         → pinCacheEdits(index, block) // 固定位置，下次自动重发            │
│                                                                          │
│      插入位置规则 (contentArray.ts):                                       │
│         有 tool_result → 紧随最后一个 tool_result 之后                     │
│         无 tool_result → 在最后一个块之前                                  │
│         如果 cache_edits 成了最后一个元素 → 追加 { type:'text', text:'.' } │
│         （API 要求消息不能以非 text 内容结尾）                              │
│                                                                          │
│      去重规则:                                                             │
│         维护 seenDeleteRefs Set                                           │
│         同一个 cache_reference 不会被重复删除                              │
│                                                                          │
│  ═══ 阶段 5：API 调用 & 响应处理 (claude.ts → query.ts) ════════════════ │
│                                                                          │
│  请求体示例：                                                              │
│  {                                                                       │
│    system: [...],                                                        │
│    tools: [...],                                                         │
│    messages: [                                                            │
│      { role: "user", content: [                                          │
│        { type: "tool_result",                                            │
│          tool_use_id: "toolu_01ABC",                                     │
│          cache_reference: "toolu_01ABC",  ← 打标签                       │
│          content: "original file content..." },                          │
│        { type: "cache_edits",              ← 删除指令                    │
│          edits: [{ type: "delete",                                       │
│                    cache_reference: "toolu_01ABC" }] },                   │
│        { type: "text", text: "." }         ← 尾部占位                    │
│      ]},                                                                 │
│      { role: "assistant", content: [...] },                              │
│      ...更多消息...                                                       │
│      { role: "user", content: [            ← 最后一条加 cache_control    │
│        { type: "tool_result", ...,                                       │
│          cache_control: { type: "ephemeral", ttl: "1h" } }               │
│      ]}                                                                  │
│    ]                                                                     │
│  }                                                                       │
│                                                                          │
│  服务端处理后返回 usage:                                                   │
│  {                                                                       │
│    cache_read_input_tokens: 75000,      // 缓存命中                      │
│    cache_creation_input_tokens: 3000,    // 新增部分（最后几条消息）       │
│    cache_deleted_input_tokens: 5200      // 累计已删除的 KV token         │
│  }                                                                       │
│                                                                          │
│  ═══ 阶段 6：后处理 (query.ts) ═════════════════════════════════════════ │
│                                                                          │
│  6a. markToolsSentToAPIState()                                           │
│      标记本批 tool 已被 API 处理 → 下一轮可以被安全删除                   │
│                                                                          │
│  6b. 计算本轮实际删除量：                                                  │
│      deletedTokens = usage.cache_deleted_input_tokens - baseline          │
│      （baseline 是上一轮返回的 cumulative 值，因为 API 是累计计数）        │
│                                                                          │
│  6c. 发出 boundary message 到对话历史：                                    │
│      createMicrocompactBoundaryMessage(trigger, 0, deletedTokens, ids)   │
│      → 作为后续参考点（autoCompact 用它判断压缩边界）                     │
│                                                                          │
│  6d. 通知 cache break detector：                                          │
│      notifyCacheDeletion() → cacheDeletionsPending = true                │
│      → 下一轮 cache_read 下降时不误报为 cache break                      │
└──────────────────────────────────────────────────────────────────────────┘
```

#### 13.6.4 Pinned Edits 的"累积重放"机制

Cache editing 有一个关键的设计细节：**所有曾经执行过的 `cache_edits` 块必须在后续每次请求中重新发送**。

```
┌──────────────────────────────────────────────────────────────────────────┐
│                   Pinned Edits 累积重放                                    │
│                                                                          │
│  原因：                                                                   │
│  服务端的 prompt cache 基于请求内容的前缀匹配。如果轮次 N 在 msg[5]       │
│  插入了 cache_edits 块，那么轮次 N+1 的 msg[5] 也必须包含相同的          │
│  cache_edits，否则 msg[5] 的内容（hash）就不同 → 缓存从此处截断。         │
│                                                                          │
│  数据结构：                                                               │
│  pinnedEdits: Array<{                                                    │
│    userMessageIndex: number    // cache_edits 所在的 user message 索引    │
│    block: CacheEditsBlock      // 完整的 cache_edits 块内容               │
│  }>                                                                      │
│                                                                          │
│  生命周期示例：                                                            │
│                                                                          │
│  轮次 10: 触发删除 tool A, B → cache_edits 插入 msg[8]                   │
│           pinnedEdits = [{ index: 8, block: {edits: [A, B]} }]           │
│                                                                          │
│  轮次 15: 触发删除 tool C    → cache_edits 插入 msg[14]                  │
│           pinnedEdits = [                                                │
│             { index: 8,  block: {edits: [A, B]} },  ← 重放历史           │
│             { index: 14, block: {edits: [C]} }       ← 新增              │
│           ]                                                              │
│                                                                          │
│  轮次 16: 无新删除                                                        │
│           addCacheBreakpoints() 仍然在 msg[8] 插入 {A,B}                 │
│           和在 msg[14] 插入 {C} ← 保持前缀一致                           │
│                                                                          │
│  重置时机：                                                               │
│  ├── /clear 命令     → resetMicrocompactState()                          │
│  ├── /compact 命令   → resetMicrocompactState()                          │
│  └── 时间触发 MC     → resetMicrocompactState()                          │
│      （缓存已冷，pinned edits 对应的服务端 KV 条目不存在了）              │
└──────────────────────────────────────────────────────────────────────────┘
```

#### 13.6.5 sentToAPI 安全门控

Cache editing 有一条重要的安全规则：**只有已经被 API 处理过的 tool_result 才能被删除**。

```
┌──────────────────────────────────────────────────────────────────────────┐
│                     sentToAPI 安全门控                                     │
│                                                                          │
│  场景：用户在一轮中并行调用了 5 个工具（流式工具执行），这些 tool_result   │
│  刚刚注册到 CachedMCState。如果 triggerThreshold 恰好满足，能否立刻        │
│  删除它们？                                                               │
│                                                                          │
│  ❌ 不能！它们的 cache_reference 还不存在于服务端 KV cache 中。            │
│  tool_result 必须先作为正常请求的一部分被服务端接收并缓存，                │
│  cache_reference 才在服务端生效，之后的请求才能通过 cache_edits 删除它。   │
│                                                                          │
│  流程：                                                                   │
│  registerToolResult()     → 加入 registeredTools, sentToAPI=false        │
│  ↓ (本轮请求发送)                                                         │
│  markToolsSentToAPI()     → sentToAPI=true                               │
│  ↓ (下一轮)                                                               │
│  getToolResultsToDelete() → 只选取 sentToAPI=true 的 tool                │
│                                                                          │
│  这意味着：tool_result 最快在注册后的第二轮才会被 cache_edits 删除。       │
└──────────────────────────────────────────────────────────────────────────┘
```

#### 13.6.6 Beta Header 锁定与 Feature Gate

Cache Editing 功能受到多重门控：

```
┌──────────────────────────────────────────────────────────────────────────┐
│  门控检查链（全部通过才启用）：                                             │
│                                                                          │
│  1. feature('CACHED_MICROCOMPACT')       编译期开关，外部构建剔除所有代码  │
│  2. isCachedMicrocompactEnabled()        GrowthBook 运行时开关            │
│  3. isModelSupportedForCacheEditing()    模型支持检查                     │
│  4. isMainThreadSource(querySource)      仅主线程（非子 Agent）           │
│  5. getAPIProvider() === 'firstParty'    仅 Anthropic 1P API             │
│                                                                          │
│  Beta Header 锁定：                                                       │
│  CACHE_EDITING_BETA_HEADER 一旦首次启用 → setCacheEditingHeaderLatched()  │
│  → 会话内持续发送，即使 GrowthBook 中途关闭该功能                         │
│  → 原因：header 是 cache key 的一部分，关掉 = cache miss                  │
│                                                                          │
│  但 useCachedMC (body 层面) 保持动态：                                    │
│  → GrowthBook 关闭后，header 仍在（缓存安全），但不再发送 cache_edits      │
│  → 实现了"安全降级"：不破坏缓存，只是停止新的删除操作                      │
└──────────────────────────────────────────────────────────────────────────┘
```

#### 13.6.7 与 API-side Context Management 的对比

除了客户端的 Cache Editing，Claude Code 还支持 **服务端 Context Management**（`apiMicrocompact.ts`），两者对比：

| 维度 | Cache Editing (客户端) | Context Management (服务端) |
|------|----------------------|---------------------------|
| 实现位置 | 客户端构造 `cache_edits` 块 | 服务端通过 `context_management.edits` 配置 |
| 消息修改 | 不修改消息内容 | 服务端自动清理 |
| 缓存影响 | 保持缓存前缀 | 不影响（服务端处理） |
| 触发策略 | 基于 tool_result 计数 | 基于 input_tokens 阈值 |
| 控制粒度 | 按 tool_use_id 精确删除 | 按策略批量清理 |
| 适用范围 | 仅 1P + 特定模型 | 更广泛（含 thinking 清理） |
| 开源可用 | 否（feature gate） | 是 |

#### 13.6.8 时间触发的 Microcompact（冷缓存降级路径）

当用户长时间不操作（超过 `gapThresholdMinutes`，默认 60 分钟），服务端缓存已经过期。此时缓存反正是冷的，改消息内容也不会造成额外代价，所以直接 **修改消息内容**（将旧 tool_result 替换为 `[Old tool result content cleared]`），减少重新写入缓存的大小。

```
时间触发流程：
  gap > threshold? ──是──→ 缓存已冷 → 直接修改内容（节省重写体积）
       │
      否
       │
  cached MC 启用? ──是──→ 缓存热 → 用 cache_edits 删除（不破坏缓存）
       │
      否
       │
  不做任何清理 → 依赖 autoCompact 处理上下文压力
```

### 13.7 Beta Header 锁定（Latch）机制

服务端的 cache key 包含 beta headers。如果某个 header 在会话中途添加/移除，会导致 cache miss。Claude Code 采用 **sticky-on latch** 模式解决：

```
┌──────────────────────────────────────────────────────────────────┐
│               Beta Header Latch 机制                              │
│                                                                  │
│  afkModeHeaderLatched    ← auto mode 激活后锁定，会话内不关闭     │
│  fastModeHeaderLatched   ← fast mode 激活后锁定，会话内不关闭     │
│  cacheEditingHeaderLatched ← cache editing 启用后锁定             │
│  thinkingClearLatched    ← 超 1h TTL 后锁定 thinking clear       │
│                                                                  │
│  生命周期：                                                       │
│  null (未评估) → true (首次激活, 锁定) → null (/clear 或 /compact) │
│                                                                  │
│  实现：bootstrap/state.ts 中的全局变量                             │
│  清除：clearBetaHeaderLatches()                                   │
└──────────────────────────────────────────────────────────────────┘
```

### 13.8 Cache TTL 策略

```
┌──────────────────────────────────────────────────────────────────┐
│                  Cache TTL 选择策略                                │
│                                                                  │
│  getCacheControl({ scope?, querySource? })                       │
│  → { type: 'ephemeral', ttl?: '1h', scope?: 'global' }          │
│                                                                  │
│  TTL 判断 should1hCacheTTL():                                    │
│  ├── Bedrock + env ENABLE_PROMPT_CACHING_1H_BEDROCK → 1h         │
│  ├── Anthropic 员工 (ant)                           → 1h         │
│  ├── 付费订阅 + 未超额                              → 1h         │
│  └── 其他                                           → 默认 5min   │
│                                                                  │
│  ⚠ TTL 资格在首次评估后 latch 到 session，防止中途超额切换         │
│  ⚠ querySource 必须在 GrowthBook allowlist 中                     │
│                                                                  │
│  成本模型：                                                       │
│  ├── cache_read   = input price × 0.1  (比正常输入便宜 90%)       │
│  ├── cache_write  = input price × 1.25 (比正常输入贵 25%)         │
│  └── 命中率高时总成本显著下降                                      │
└──────────────────────────────────────────────────────────────────┘
```

### 13.9 Cache Break 检测系统

`src/services/api/promptCacheBreakDetection.ts` 实现了一套全面的缓存中断检测：

#### 13.9.1 两阶段检测

```
Phase 1 (pre-call) — recordPromptState():
  ├── 计算 system prompt hash（去除 cache_control 后）
  ├── 计算 tool schemas hash
  ├── 计算 cache_control hash（含 scope/TTL 信息）
  ├── 记录 model, betas, fastMode, effort 等
  └── 与上一轮对比 → pendingChanges（哪些字段变了）

Phase 2 (post-call) — checkResponseForCacheBreak():
  ├── 获取 API 返回的 cache_read_input_tokens
  ├── 与上一轮的值对比
  │   ├── 下降 > 5% 且绝对值 > 2000 → 判定为 cache break
  │   └── 否则 → 正常
  ├── 结合 pendingChanges 生成原因说明
  │   ├── "system prompt changed (+120 chars)"
  │   ├── "tools changed (+1/-0 tools)"
  │   ├── "model changed (sonnet → opus)"
  │   ├── "possible 5min TTL expiry"
  │   └── "likely server-side (<5min gap)"
  ├── 发送 tengu_prompt_cache_break 分析事件
  └── 写入 diff 文件供调试
```

#### 13.9.2 排除误报

| 场景 | 处理 |
|------|------|
| Cache editing 删除了内容 | `notifyCacheDeletion()` → 标记 `cacheDeletionsPending`，跳过下一次检测 |
| Compact 压缩了对话 | `notifyCompaction()` → 重置 baseline（`prevCacheReadTokens = null`） |
| 时间触发 microcompact | 同上，内容变了所以 cache 自然 miss |
| Haiku 模型 | `isExcludedModel()` → 跳过（caching 行为不同） |
| 子 Agent 首次调用 | `prevCacheRead === null` → 跳过 |

### 13.10 CacheSafeParams：Fork Agent 共享缓存

子 Agent（prompt suggestion、session memory、/btw 等）如果想复用主循环的缓存：

```
┌──────────────────────────────────────────────────────────────────┐
│               CacheSafeParams — Fork 共享缓存机制                  │
│                                                                  │
│  saveCacheSafeParams():                                          │
│    主循环每轮结束后保存当前的缓存安全参数                          │
│                                                                  │
│  CacheSafeParams = {                                             │
│    systemPrompt      // 必须与主循环相同                          │
│    userContext        // 必须与主循环相同                          │
│    systemContext      // 必须与主循环相同                          │
│    toolUseContext     // 包含 thinkingConfig → 影响 cache key     │
│    forkContextMessages // 消息前缀 → 保持共享                     │
│  }                                                               │
│                                                                  │
│  runForkedAgent():                                               │
│    ├── 使用 CacheSafeParams 构建请求 → 命中主循环缓存             │
│    ├── skipCacheWrite=true → cache_control 移到倒数第二条         │
│    │   → fork 的最后一条消息不写缓存 → 不污染主循环缓存            │
│    └── maxOutputTokens 会影响 budget_tokens → 改变 cache key      │
│        → 仅在不需要缓存共享时使用                                  │
└──────────────────────────────────────────────────────────────────┘
```

### 13.11 全链路示意：一次 API 调用的缓存处理

```
┌──────────────────────────────────────────────────────────────────────┐
│               一次 API 调用的 Prompt Cache 全链路                      │
│                                                                      │
│  query() → prepare phase                                             │
│    │                                                                 │
│    ├── 1. microcompactMessages()                                     │
│    │     ├── 时间触发检查 → 冷缓存 → 直接清内容                      │
│    │     └── cached MC → 注册 tool_result → 队列 cache_edits         │
│    │                                                                 │
│    ├── 2. getSystemPrompt()                                          │
│    │     └── resolveSystemPromptSections() → 记忆化读取               │
│    │                                                                 │
│    └── 3. 进入 paramsFromContext()                                    │
│          │                                                           │
│          ├── buildSystemPromptBlocks()                                │
│          │   └── splitSysPromptPrefix() → 按 boundary 拆 block       │
│          │       → 每个 block 加 cache_control { ephemeral, ttl, scope } │
│          │                                                           │
│          ├── toolToAPISchema() × N                                    │
│          │   └── 缓存的 base schema + 运行时 overlay                 │
│          │                                                           │
│          ├── Beta Header Latch 评估                                   │
│          │   └── afk / fast / cacheEditing / thinkingClear            │
│          │                                                           │
│          ├── recordPromptState() ← Phase 1 缓存中断检测               │
│          │                                                           │
│          ├── consumePendingCacheEdits() ← 获取待发 cache_edits        │
│          │                                                           │
│          └── addCacheBreakpoints()                                    │
│              ├── 单标记定位（最后一条消息）                             │
│              ├── 为 tool_result 加 cache_reference                    │
│              ├── 插入 pinned cache_edits（历史）                      │
│              └── 插入 new cache_edits（本轮）                         │
│                                                                      │
│  API 请求发出 → stream 响应                                           │
│    │                                                                 │
│    ├── 解析 usage:                                                    │
│    │   ├── cache_read_input_tokens                                   │
│    │   ├── cache_creation_input_tokens                               │
│    │   ├── cache_creation.ephemeral_1h_input_tokens                  │
│    │   ├── cache_creation.ephemeral_5m_input_tokens                  │
│    │   └── cache_deleted_input_tokens (cache editing)                │
│    │                                                                 │
│    ├── checkResponseForCacheBreak() ← Phase 2 缓存中断检测            │
│    │                                                                 │
│    └── markToolsSentToAPIState() ← 标记 tool 已发送，可删除           │
│                                                                      │
│  费用计算：                                                           │
│  cost = input × price + output × price                               │
│       + cache_read × (price × 0.1)  ← 便宜 90%                      │
│       + cache_write × (price × 1.25) ← 贵 25%                       │
└──────────────────────────────────────────────────────────────────────┘
```

### 13.12 设计决策汇总

| 决策 | 动机 | 实现位置 |
|------|------|----------|
| System prompt 记忆化 | 避免逐轮重算导致内容变化 → cache miss | `systemPromptSections.ts` |
| 静态/动态边界标记 | 静态部分可全局共享 (`scope: 'global'`) | `prompts.ts`, `api.ts` |
| 单 `cache_control` 标记 | Mycro 服务端内存优化 | `addCacheBreakpoints()` |
| Beta header sticky-on latch | 防止中途 toggle 改变 cache key | `bootstrap/state.ts` |
| TTL 资格 session latch | 防止超额状态切换 → TTL 变化 → miss | `should1hCacheTTL()` |
| Tool schema 内部缓存 | 避免重复计算 JSON Schema | `toolToAPISchema()` |
| 追加式工具排列 | MCP 动态工具只影响尾部 | `claude.ts` |
| Cache editing (cache_edits) | 不改内容的 tool_result 压缩 | `microCompact.ts` |
| skipCacheWrite for forks | 一次性 fork 不污染主缓存 | `forkedAgent.ts` |
| Cache break detection | 监控 + 分析 + diff | `promptCacheBreakDetection.ts` |
| 时间触发 MC | 超 TTL 时缓存已冷，直接改内容更划算 | `timeBasedMCConfig.ts` |

---

*基于 claude-code v1.0.0-dev 源码分析整理；图示与 [architecture.md](./architecture.md) 对齐。*
