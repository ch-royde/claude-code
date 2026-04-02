# Claude Code Architecture — 01 Core Conversation Loop

## Trigger

Use this skill when you need to understand how Claude Code's conversation loop works, including the query engine, state management, message flow, streaming, auto-compact, and the multi-turn agent cycle.

---

## 1. State Management (`src/state/`)

### 1.1 Generic Store (`store.ts`)

A minimal Flux-like store — no classes, pure factory + closure:

```typescript
type Listener = () => void
type OnChange<T> = (args: { newState: T; oldState: T }) => void

export type Store<T> = {
  getState: () => T
  setState: (updater: (prev: T) => T) => void
  subscribe: (listener: Listener) => () => void
}

export function createStore<T>(
  initialState: T,
  onChange?: OnChange<T>,
): Store<T>
```

- `setState` uses `Object.is(next, prev)` for referential equality short-circuit
- On change: calls optional `onChange` first, then notifies all `subscribe` listeners

### 1.2 AppState (`AppStateStore.ts`)

The mega-type holding all application state:

```typescript
export type AppState = DeepImmutable<{
  settings: SettingsJson
  verbose: boolean
  mainLoopModel: ModelSetting
  statusLineText: string | undefined
  toolPermissionContext: ToolPermissionContext
  mcp: { clients: MCPServerConnection[]; resources: Record<string, ServerResource[]> }
  plugins: LoadedPlugin[]
  tasks: Record<string, TaskState>
  todos: Record<string, TodoItem[]>
  speculation: SpeculationState
  // ... 80+ fields covering permissions, fast mode, effort, advisor,
  //     attribution, ultraplan, bridge, swarm, expanded views, etc.
}>
```

- `getDefaultAppState()`: Returns complete initial state (permission mode lazy-loaded based on teammate context)
- `AppStateStore = Store<AppState>` type alias

### 1.3 React Binding (`AppState.tsx`)

- `AppStateProvider` wraps `createStore(initialState, onChangeAppState)`
- Exports: `useAppState`, `useSetAppState`, `useAppStateStore`, `useAppStateMaybeOutsideOfProvider`
- Nesting `AppStateProvider` is **forbidden** (throws)

### 1.4 Side Effects (`onChangeAppState.ts`)

Synchronous observer hook on `createStore`'s `onChange`:

```typescript
export function onChangeAppState({
  newState,
  oldState,
}: { newState: AppState; oldState: AppState })
```

Triggered side effects:
- `toolPermissionContext.mode` change → `notifySessionMetadataChanged`, `notifyPermissionModeChanged`
- `mainLoopModel` change → user settings + `setMainLoopModelOverride`
- `expandedView`, `verbose` change → `saveGlobalConfig`
- `settings` change → clear auth cache, `applyConfigEnvironmentVariables`

---

## 2. Query Loop (`src/query.ts`)

### 2.1 Public API

```typescript
export type QueryParams = {
  messages: Message[]
  systemPrompt: SystemPrompt
  userContext: { [k: string]: string }
  systemContext: { [k: string]: string }
  canUseTool: CanUseToolFn
  toolUseContext: ToolUseContext
  fallbackModel?: string
  querySource: QuerySource
  maxOutputTokensOverride?: number
  maxTurns?: number
  skipCacheWrite?: boolean
  taskBudget?: { total: number }
  deps?: QueryDeps
}

export async function* query(
  params: QueryParams,
): AsyncGenerator<
  StreamEvent | RequestStartEvent | Message | TombstoneMessage | ToolUseSummaryMessage,
  Terminal  // { reason: 'completed' | 'max_turns' | 'budget' | ... }
>
```

### 2.2 Internal Mutable State

```typescript
type State = {
  messages: Message[]
  toolUseContext: ToolUseContext
  autoCompactTracking: AutoCompactTrackingState | undefined
  maxOutputTokensRecoveryCount: number
  hasAttemptedReactiveCompact: boolean
  maxOutputTokensOverride: number | undefined
  pendingToolUseSummary: Promise<ToolUseSummaryMessage | null> | undefined
  stopHookActive: boolean | undefined
  turnCount: number
  transition: Continue | undefined  // why previous iteration continued
}
```

### 2.3 Loop Pipeline (per turn)

```
1. applyToolResultBudget → trim oversized tool results
2. Optional HISTORY_SNIP → truncate old messages
3. microcompact → API-level context management
4. Optional CONTEXT_COLLAPSE → fold old context
5. autocompact → if token budget triggers
6. Token blocking check → wait if needed
7. deps.callModel → streaming API call
   └─ prependUserContext(messages, userContext) + systemPrompt
8. Consume stream → assistant content, stream events, errors
9. Handle abort / error / fallback model
10. If NO tool_use in response:
    ├─ Run stop hook
    ├─ Check token budget
    └─ return Terminal { reason: 'completed' }
11. If HAS tool_use:
    ├─ StreamingToolExecutor OR runTools (parallel/sequential)
    ├─ Process attachments, queued commands, memory prefetch
    ├─ Append assistant + tool_result + attachment messages
    └─ Update State → next iteration (back to step 1)
```

### 2.4 Dependency Injection

```typescript
// Production vs test deps
const deps = params.deps ?? productionDeps()
// deps includes: callModel, microcompact, autocompact, uuid, etc.
```

### 2.5 Transition Reasons

The loop tracks **why** it continues via `State.transition`:
- `tool_use` — model requested tool execution
- `reactive_compact` — compact succeeded, retry with fewer tokens
- `max_output_recovery` — increased `max_output_tokens` after truncation
- `stop_hook_blocked` — stop hook prevented termination
- `token_budget_remaining` — budget not exhausted, auto-continue

---

## 3. QueryEngine (`src/QueryEngine.ts`)

### 3.1 Purpose

Facade for SDK/headless usage — wraps `query()` with transcript management, usage tracking, permission accumulation, and message normalization.

### 3.2 Configuration

```typescript
export type QueryEngineConfig = {
  cwd: string
  tools: Tools
  commands: Command[]
  mcpClients: MCPServerConnection[]
  agents: AgentDefinition[]
  canUseTool: CanUseToolFn
  getAppState: () => AppState
  setAppState: (f: (prev: AppState) => AppState) => void
  initialMessages?: Message[]
  readFileCache: FileStateCache
  maxTurns?: number
  maxBudgetUsd?: number
  taskBudget?: { total: number }
  snipReplay?: (msg: Message, store: Message[]) => { messages: Message[]; executed: boolean } | undefined
  // ... 20+ more config fields
}
```

### 3.3 Submit Message Flow

```typescript
async *submitMessage(
  prompt: string | ContentBlockParam[],
  options?: { uuid?: string; isMeta?: boolean },
): AsyncGenerator<SDKMessage, void, unknown>
```

**Steps:**
1. Wrap `canUseTool` to accumulate SDK `permissionDenials`
2. `fetchSystemPromptParts` + `processUserInput` (slash commands, attachments)
3. Append user messages to `mutableMessages`
4. `recordTranscript` / `flushSessionStorage` (crash-recoverable)
5. `setAppState` update `alwaysAllowRules.command`
6. Build `ProcessUserInputContext` with `getAppState`/`setAppState`
7. `yield buildSystemInitMessage(...)` to SDK
8. If `!shouldQuery` → echo local command result only
9. Otherwise: `for await (const message of query({ ... }))`:
   - Map to `SDKMessage` (assistant/user/stream_event/attachment/system/tool_use_summary/result)
   - Handle snip boundary, budget, max_turns, structured output retry

### 3.4 Factory Function: `ask()`

Convenience wrapper:
```typescript
export async function* ask(params) {
  const engine = new QueryEngine(config)
  yield* engine.submitMessage(prompt)
  // finally: setReadFileCache(engine.getReadFileState())
  // if HISTORY_SNIP enabled: inject snipReplay
}
```

---

## 4. ToolUseContext — The Bridge Contract

```typescript
export type ToolUseContext = {
  options: {
    commands: Command[]
    tools: Tools
    mcpClients: MCPServerConnection[]
    agentDefinitions: AgentDefinitionsResult
    refreshTools?: () => Tools
    // ... debug, verbose, model, thinking config, etc.
  }
  abortController: AbortController
  readFileState: FileStateCache
  getAppState(): AppState
  setAppState(f: (prev: AppState) => AppState): void
  setAppStateForTasks(f: (prev: AppState) => AppState): void
  handleElicitation?: (params) => Promise<ElicitResult>
  // ... 20+ more fields
}
```

This is the **contract between the UI store and the model loop**. Tools never import the store directly — they access state exclusively through `ToolUseContext`.

---

## 5. Connection Diagram

```
main.tsx / REPL.tsx                    SDK / headless
       │                                      │
       ▼                                      ▼
createStore(state, onChangeAppState)    QueryEngine(config)
       │                                      │
       ▼                                      ▼
   AppStateProvider                    submitMessage(prompt)
       │                                      │
       ▼                                      ▼
  query({ toolUseContext })  ◄────────  query({ toolUseContext })
       │                                      │
       ▼                                      ▼
  ToolUseContext.getAppState() / setAppState()
       │
       ▼
  onChangeAppState() → disk/CCR/credentials side effects
```

---

## 6. Design Patterns Summary

| Pattern | Where |
|---------|-------|
| Flux-like unidirectional data flow | `store.ts` → `AppState` → `onChangeAppState` |
| Async generator pipeline | `submitMessage` → `query` → `queryLoop` |
| Dependency injection | `QueryEngineConfig`, `QueryParams.deps` |
| State machine | `queryLoop` `State` + `transition` + `continue`/`return` branches |
| Decorator wrapping | `wrappedCanUseTool` extends permission behavior |
| Feature flag DCE | `feature('HISTORY_SNIP')`, `COORDINATOR_MODE` |
| Facade | `QueryEngine` encapsulates transcript + usage + snip + orphan permission |
