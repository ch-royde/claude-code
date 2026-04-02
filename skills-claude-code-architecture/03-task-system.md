# Claude Code Architecture — 03 Task System

## Trigger

Use this skill when you need to understand how Claude Code manages background tasks, including local shell tasks, local agent tasks, remote agents, in-process teammates, and dream tasks.

---

## 1. Task Type Definitions (`src/Task.ts`)

### 1.1 Core Types

```typescript
export type TaskType =
  | 'local_bash'
  | 'local_agent'
  | 'remote_agent'
  | 'in_process_teammate'
  | 'local_workflow'
  | 'monitor_mcp'
  | 'dream'

export type TaskStatus = 'pending' | 'running' | 'completed' | 'failed' | 'killed'

export type TaskHandle = { taskId: string; cleanup?: () => void }
export type SetAppState = (f: (prev: AppState) => AppState) => void
export type TaskContext = {
  abortController: AbortController
  getAppState: () => AppState
  setAppState: SetAppState
}
```

### 1.2 TaskStateBase

```typescript
export type TaskStateBase = {
  id: string
  type: TaskType
  status: TaskStatus
  description: string
  toolUseId?: string
  startTime: number
  endTime?: number
  totalPausedMs?: number
  outputFile: string
  outputOffset: number
  notified: boolean
}
```

### 1.3 Task Interface

```typescript
export type Task = {
  name: string
  type: TaskType
  kill(taskId: string, setAppState: SetAppState): Promise<void>
}
```

Only `kill` is dispatched polymorphically. `spawn` and `render` are **not** — they were removed in refactor #22546.

### 1.4 Task ID Generation

```typescript
const TASK_ID_PREFIXES: Record<string, string> = {
  local_bash: 'b',
  local_agent: 'a',
  remote_agent: 'r',
  in_process_teammate: 't',
  local_workflow: 'w',
  monitor_mcp: 'm',
  dream: 'd',
}
// generateTaskId(type) → prefix + 8-char random hex
```

---

## 2. Task Registry (`src/tasks.ts`)

```typescript
getAllTasks(): Task[] = [
  LocalShellTask,
  LocalAgentTask,
  RemoteAgentTask,
  DreamTask,
  // Feature-gated:
  feature('WORKFLOW_SCRIPTS') ? LocalWorkflowTask : null,
  feature('MONITOR_TOOL') ? MonitorMcpTask : null,
].filter(Boolean)

getTaskByType(type: TaskType): Task | undefined
```

**Note:** `InProcessTeammateTask` is intentionally **not** in `getAllTasks()` — its kill path is referenced directly.

---

## 3. LocalShellTask (`src/tasks/LocalShellTask/`)

### 3.1 State

```typescript
export type LocalShellTaskState = TaskStateBase & {
  command: string
  shellCommand: ShellCommand
  isBackgrounded: boolean
  agentId?: AgentId
  kind?: 'bash' | 'monitor'
}
```

### 3.2 Lifecycle

| Function | Role |
|----------|------|
| `spawnShellTask` | Create task state, register in AppState |
| `registerForeground` | Mark as foreground (UI blocks for completion) |
| `backgroundTask` | Convert foreground → background |
| `backgroundAll` | Background all running tasks (includes agent tasks via `backgroundAgentTask`) |
| `backgroundExistingForegroundTask` | Background one specific foreground task |
| `markTaskNotified` | Mark user has been notified of completion |
| `unregisterForeground` | Remove from foreground tracking |

### 3.3 Stall Watchdog

Monitors output growth — if no new output for **45 seconds** and tail looks like an interactive prompt, enqueues a pending notification. Monitor-kind tasks skip this check.

### 3.4 Kill

`killTask`: kills shell process, cleans up timeouts, `evictTaskOutput`, dequeues notifications.
`killShellTasksForAgent`: kills all shell tasks belonging to a specific agent.

---

## 4. LocalAgentTask (`src/tasks/LocalAgentTask/`)

### 4.1 State

```typescript
export type LocalAgentTaskState = TaskStateBase & {
  agentId: AgentId
  prompt: string
  selectedAgent: string
  agentType: string
  model: string
  abortController: AbortController
  cleanupFn?: () => void
  error?: string
  result?: string
  progress: AgentProgress
  messages: Message[]
  isBackgrounded: boolean
  pendingMessages: Message[]
  retain?: boolean
  diskLoaded?: boolean
  evictAfter?: number
}
```

### 4.2 Progress Tracking

```typescript
createProgressTracker(): ProgressTracker
updateProgressFromMessage(msg): AgentProgress  // from usage + tool_use
createActivityDescriptionResolver(): ActivityDescriptionResolver
```

### 4.3 Lifecycle Functions

| Function | Role |
|----------|------|
| `registerAsyncAgent` | Register background agent, attach to parent AbortController |
| `registerAgentForeground` | Register foreground agent (Promise signal + optional auto-background timer) |
| `backgroundAgentTask` | Transition foreground → background |
| `unregisterAgentForeground` | Clean up foreground state |
| `completeAgentTask` | Mark completed, emit SDK event |
| `failAgentTask` | Mark failed with error |
| `killAsyncAgent` | Abort + cleanup |
| `killAllRunningAgentTasks` | Bulk kill |
| `updateAgentProgress` | Update progress in AppState |
| `updateAgentSummary` | Optional `emitTaskProgress` for SDK |

### 4.4 Notifications

`enqueueAgentNotification`: Formats XML block + `enqueuePendingNotification` + `abortSpeculation` (interrupts idle speculation when agent completes).

### 4.5 Disk Integration

`initTaskOutputAsSymlink`: Points task output file to agent transcript (avoids duplication).
On termination: `evictTaskOutput` frees disk.

---

## 5. RemoteAgentTask (`src/tasks/RemoteAgentTask/`)

### 5.1 State

```typescript
export type RemoteAgentTaskState = TaskStateBase & {
  remoteTaskType: 'remote-agent' | 'ultraplan' | 'ultrareview' | 'autofix-pr' | 'background-pr'
  sessionId: string
  command: string
  title?: string
  todoList?: TodoItem[]
  log: SDKMessage[]
  isLongRunning: boolean
  pollStartedAt: number
  isRemoteReview?: boolean
  reviewProgress?: ReviewProgress
  // ultraplan-specific fields...
}
```

### 5.2 Registration & Polling

```typescript
registerRemoteAgentTask(params):
  → generateTaskId('remote_agent')
  → initTaskOutput
  → registerTask
  → persistRemoteAgentMetadata (sidecar file)
  → startRemoteSessionPolling → returns cleanup
```

**Polling** (~1s interval):
1. `pollRemoteSessionEvents` → accumulate log, `appendTaskOutput`
2. Check: archived? → registered completion checker? → ultraplan/review stable idle (5 no-growth polls)?
3. 30min remote-review timeout
4. Parse plan/review/todo/progress from log messages

### 5.3 Session Restore

`restoreRemoteAgentTasks`: On startup, reads sidecar metadata → `fetchSession` → if not 404/archived → rebuild state + restart polling.

### 5.4 Kill

Sets killed + notified → `emitTaskTerminatedSdk` → `archiveRemoteSession` → `evictTaskOutput` → `removeRemoteAgentMetadata`.

---

## 6. InProcessTeammateTask (`src/tasks/InProcessTeammateTask/`)

### 6.1 Identity & State

```typescript
export type TeammateIdentity = {
  agentId: AgentId
  team: string
  planModeRequired: boolean
  parentSessionId: string
  // ...
}

export type InProcessTeammateTaskState = TaskStateBase & {
  identity: TeammateIdentity
  prompt: string
  model: string
  selectedAgent: string
  teammateAbortController: AbortController  // whole teammate lifecycle
  currentTurnAbortController: AbortController  // current turn only
  permissionMode: PermissionMode
  messages: Message[]  // UI mirror, capped
  pendingUserMessages: UserMessage[]
}

// UI cap to prevent memory bloat
const TEAMMATE_MESSAGES_UI_CAP = 50
```

### 6.2 Key Functions

| Function | Role |
|----------|------|
| `requestTeammateShutdown` | Signal teammate to stop |
| `appendTeammateMessage` | Add message (with cap enforcement) |
| `injectUserMessageToTeammate` | Push user message into pending queue |
| `findTeammateTaskByAgentId` | Lookup by agent ID |
| `getAllInProcessTeammateTasks` | All teammate tasks |
| `getRunningTeammatesSorted` | Sorted by start time |

---

## 7. DreamTask (`src/tasks/DreamTask/`)

### 7.1 State

```typescript
export type DreamPhase = 'starting' | 'updating'

export type DreamTaskState = TaskStateBase & {
  phase: DreamPhase
  sessionsReviewing: string[]
  filesTouched: string[]
  priorMtime: number  // for consolidation lock rollback
}
```

### 7.2 Lifecycle

| Function | Role |
|----------|------|
| `registerDreamTask` | Create with 'starting' phase |
| `addDreamTurn` | Append turn (max ~30 turns) |
| `completeDreamTask` | Immediately notified (no model notification path) |
| `failDreamTask` | Same — immediately notified |

### 7.3 Kill

Aborts + `rollbackConsolidationLock(priorMtime)` — aligns with fork failure paths.
Depends on `services/autoDream/consolidationLock.js`.

---

## 8. Task Framework Shared Utilities

Located in `src/utils/task/`:
- `framework.ts`: `registerTask`, `updateTaskState` — common AppState manipulation
- `diskOutput.ts`: `getTaskOutputPath`, `initTaskOutput`, `appendTaskOutput`, `evictTaskOutput`
- Task progress emission for SDK consumers

---

## 9. Task Lifecycle Diagram

```
                    ┌──────────┐
                    │  pending  │
                    └─────┬────┘
                          │ spawn/register
                          ▼
                    ┌──────────┐
              ┌─────│ running   │─────┐
              │     └─────┬────┘     │
              │           │          │
         background   complete    fail/kill
              │           │          │
              ▼           ▼          ▼
        (still running) ┌─────┐  ┌──────┐
                        │done │  │killed│
                        └─────┘  └──────┘
                        
  isTerminalTaskStatus() → completed | failed | killed
```
