# Claude Code Architecture — 02 Tool System

## Trigger

Use this skill when you need to understand how Claude Code's tool system works, including tool definition, registration, permission checking, execution, progress reporting, and how individual tools (Agent, Bash, File*, MCP, WebSearch, Todo, Task) are implemented.

---

## 1. Tool Type Definition (`src/Tool.ts`)

### 1.1 Core Types

```typescript
export type ToolInputJSONSchema = {
  type: 'object'
  properties?: { [x: string]: unknown }
}

export type ToolResult<T> = {
  data: T
  newMessages?: Message[]
  contextModifier?: ContextModifier
  mcpMeta?: { _meta?: Record<string, unknown> }
}

export type ToolProgress<P> = { toolUseID: string; data: P }
```

### 1.2 Tool Interface

Built via `buildTool(def: ToolDef)`:

| Member | Purpose |
|--------|---------|
| `call(args, context, canUseTool, parentMessage, onProgress?)` | Execute the tool |
| `inputSchema` / `inputJSONSchema` | Zod or JSON Schema for validation |
| `validateInput?` | Pre-permission validation |
| `checkPermissions` | Tool-specific permission check (default: `allow`) |
| `isConcurrencySafe` / `isReadOnly` | Concurrency & safety semantics |
| `isDestructive?` | Marks destructive operations |
| `interruptBehavior?` | `'cancel' \| 'block'` |
| `shouldDefer` / `alwaysLoad` | ToolSearch lazy loading |
| `isMcp` / `mcpInfo` | MCP tool marker |
| `maxResultSizeChars` | Threshold for persisting large results to disk |
| `mapToolResultToToolResultBlockParam` | Maps result to API block |
| `render*` functions | UI rendering hooks |

### 1.3 buildTool Defaults

```typescript
const TOOL_DEFAULTS = {
  isEnabled: () => true,
  isConcurrencySafe: false,
  isReadOnly: false,
  checkPermissions: () => ({ behavior: 'allow' }),
  toAutoClassifierInput: () => '',
  userFacingName: def.name,
}
```

---

## 2. Tool Registration (`src/tools.ts`)

### 2.1 Base Tool List

`getAllBaseTools()` returns a static array containing:
- `AgentTool`, `BashTool`, `FileReadTool`, `FileEditTool`, `FileWriteTool`
- `GlobTool`, `GrepTool`, `WebSearchTool`, `WebFetchTool`
- `TodoWriteTool` (when `!isTodoV2Enabled()`)
- `TaskCreateTool`, `TaskUpdateTool`, `TaskListTool`, `TaskGetTool`, `TaskOutputTool`, `TaskStopTool` (when `isTodoV2Enabled()`)
- `MCPTool`, `ListMcpResourcesTool`, `ReadMcpResourceTool`
- `NotebookEditTool`, `REPLTool`, `PowerShellTool`, `SleepTool`
- Feature-gated: `AgentTool` variants, `BriefTool`, `EnterPlanModeTool`, `ConfigTool`, etc.

### 2.2 Tool Assembly Pipeline

```typescript
getTools(permissionContext)
  → getAllBaseTools()
  → filter by CLAUDE_CODE_SIMPLE (only Bash+Read+Edit)
  → filterToolsByDenyRules (permission deny rules)
  → remove REPL_ONLY_TOOLS if REPL mode
  → filter by isEnabled()

assembleToolPool(permissionContext, mcpTools)
  → built-in tools + filtered MCP tools
  → sort by name → uniqBy('name') (built-in wins on collision)
  → ensures prompt cache prefix stability
```

### 2.3 Key Principle

Built-in tools with the same name **always** shadow MCP tools — this guarantees stable prompt cache prefixes.

---

## 3. Individual Tool Implementations

### 3.1 AgentTool (`src/tools/AgentTool/`)

**20 files** — the most complex tool in the system.

**Input Schema** (lazy Zod, feature-gated fields):
- `description`, `prompt`, `subagent_type?`, `model?`, `run_in_background?`
- Multi-agent: `name?`, `team_name?`, `mode?` (permission mode)
- `isolation?`: `worktree` | `remote` (ant build only)
- `cwd?` (KAIROS gate may omit)

**Execution Flow:**
```
1. team_name + name → spawnTeammate (shared/spawnMultiAgent.ts)
2. Fork detection → FORK_AGENT (inherits parent tools + system prompt)
3. Normal agent → resolve from agentDefinitions, check deny rules
4. isolation === 'remote' → teleportToRemote + registerRemoteAgentTask
5. Determine shouldRunAsync (background, coordinator, fork, KAIROS, etc.)
6. Async: registerAsyncAgent + runAsyncAgentLifecycle → immediate return
7. Sync: runWithAgentContext + runAgent → stream progress
```

**Permission Model:**
- Non-auto mode: `{ behavior: 'allow' }`
- Auto mode (ant build): `{ behavior: 'passthrough' }` → delegate to classifier

**Progress:**
- `agent_progress` (first user message, subsequent tool_use/tool_result)
- Child shell `bash_progress` / `powershell_progress` forwarded to parent/SDK

**Key Properties:** `isConcurrencySafe: true`, `isReadOnly: true` (permissions delegate to sub-tools)

### 3.2 BashTool (`src/tools/BashTool/`)

**Input:** `command`, `timeout?`, `description?`, `run_in_background?`, `dangerouslyDisableSandbox?`
- Hidden `_simulatedSedEdit` for permission preview (omitted from model schema)

**Execution:**
- If `_simulatedSedEdit`: `applySedEdit` → direct file write
- Otherwise: `runShellCommand` async generator → loop `next()` yielding `bash_progress`
- Post-execution: `interpretCommandResult`, `trackGitOperations`, large output → tool-results file

**Permission:** `bashToolHasPermission` with `preparePermissionMatcher` (compound commands: any match passes)

**Key Properties:**
- `isConcurrencySafe`: only when `isReadOnly(input)` is true
- `maxResultSizeChars: 30_000`

### 3.3 FileEditTool (`src/tools/FileEditTool/`)

**Input:** `file_path`, `old_string`, `new_string`, `replace_all?`
**Output:** `filePath`, `oldString`, `newString`, `originalFile`, `structuredPatch`, `gitDiff?`

**Execution:**
- `validateInput`: team mem secrets, deny rules, UNC paths, file size, unread/dirty-read, multi-match, settings validation
- `call`: mkdir → fileHistory → critical section (disk mtime vs readFileState compare) → `writeTextContent` → LSP/VSCode notify → skill discovery → readFileState update

**Permission:** `checkWritePermissionForTool` + path wildcard matching
**Key Properties:** Non-concurrent (default), `strict: true`

### 3.4 FileReadTool (`src/tools/FileReadTool/`)

**Input:** `file_path`, `offset?`, `limit?`, `pages?` (PDF range)
**Output:** Discriminated union — `text | image | notebook | pdf | parts | file_unchanged`

**Execution:** Token/size limits, PDF/image resize/notebook branches
**Permission:** `checkReadPermissionForTool` + deny/UNC/device path blacklist
**Key Properties:** `maxResultSizeChars: Infinity` (avoid Read→persist→Read loop), `isConcurrencySafe: true`, `isReadOnly: true`

### 3.5 FileWriteTool (`src/tools/FileWriteTool/`)

**Input:** `file_path` (absolute), `content`
**Output:** `type: 'create' | 'update'`, `filePath`, `content`, `structuredPatch`

**Must-Read-First Rule:** `validateInput` checks `readFileState` + mtime; `call` re-validates atomically
**Permission:** Same as FileEditTool

### 3.6 MCPTool (`src/tools/MCPTool/`)

**Base Shell** (`MCPTool.ts`):
- `inputSchema`: `z.object({}).passthrough()`
- `call`: returns `''` (placeholder — real logic injected at connection time)
- `checkPermissions`: `{ behavior: 'passthrough' }`

**Runtime Instances** (created in `mcp/client.ts` `fetchToolsForClient`):
```typescript
// For each MCP tool:
{ ...MCPTool, name, mcpInfo, inputJSONSchema: tool.inputSchema,
  isConcurrencySafe, isReadOnly, isDestructive  // from MCP annotations
  call(args, context, _, parentMessage, onProgress) {
    // emit mcp_progress 'started'
    // callMCPToolWithUrlElicitationRetry
    // emit 'completed' / 'failed'
    // return { data: content, mcpMeta? }
  }
}
```

### 3.7 WebSearchTool (`src/tools/WebSearchTool/`)

**Input:** `query` (min 2 chars), `allowed_domains?`, `blocked_domains?` (mutually exclusive)

**Execution:**
- Constructs `BetaWebSearchTool20250305` with `max_uses: 8`
- Uses `queryModelWithStreaming` + `extraToolSchemas`
- Streams: `input_json_delta` → progress `query_update`; `web_search_tool_result` → `search_results_received`

**Key Properties:** `shouldDefer: true`, `isConcurrencySafe: true`, `isReadOnly: true`
**Availability:** Depends on API provider + model (firstParty / select Vertex / Foundry)

### 3.8 TodoWriteTool (`src/tools/TodoWriteTool/`)

**Input:** `todos: TodoListSchema()`
**Execution:** Read/write `appState.todos[todoKey]`; optional verification nudge (GrowthBook-gated)
**Key Properties:** `shouldDefer: true`, `isEnabled: !isTodoV2Enabled()`, hidden UI (`userFacingName: ''`)

### 3.9 TaskCreateTool (`src/tools/TaskCreateTool/`)

**Input:** `subject`, `description`, `activeForm?`, `metadata?`
**Execution:** `createTask` → `executeTaskCreatedHooks` (blocking error → delete + throw)
**Key Properties:** `shouldDefer: true`, `isEnabled: isTodoV2Enabled()`, `isConcurrencySafe: true`

---

## 4. Shared Utilities (`src/tools/shared/`)

| File | Purpose |
|------|---------|
| `spawnMultiAgent.ts` | Teammate spawning (tmux/iTerm/in-process), CLI flag propagation, mailbox first message, task registration |
| `gitOperationTracking.ts` | Bash/PowerShell git/gh/pr/curl regex detection + analytics tracking |

---

## 5. Tool Permission Comparison

| Tool | Permission Mode | Concurrency | Read-Only |
|------|----------------|-------------|-----------|
| AgentTool | Non-auto: allow; Auto: passthrough | Yes | Yes (delegates) |
| BashTool | `bashToolHasPermission` matcher | Only if read-only cmd | Depends |
| FileEditTool | `checkWritePermissionForTool` | No | No |
| FileReadTool | `checkReadPermissionForTool` | Yes | Yes |
| FileWriteTool | `checkWritePermissionForTool` | No | No |
| MCPTool | `passthrough` + rule suggestions | From annotations | From annotations |
| WebSearchTool | `passthrough` | Yes | Yes |
| TodoWriteTool | `allow` | No | No |
| TaskCreateTool | Default `allow` | Yes | — |
