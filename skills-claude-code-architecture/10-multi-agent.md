# Claude Code Architecture — 10 Multi-Agent System

## Trigger

Use this skill when you need to understand how Claude Code implements multi-agent capabilities, including the swarm system (tmux/iTerm/in-process backends), coordinator mode, teammate lifecycle, and agent spawning patterns.

---

## 1. Two Multi-Agent Paradigms

Claude Code has **two distinct** multi-agent systems:

| System | Location | Model |
|--------|----------|-------|
| **Swarm** | `src/utils/swarm/` | Multiple terminal panes or in-process threads; peer teammates |
| **Coordinator** | `src/coordinator/` | Single-process multi-worker API; hierarchical delegation |

---

## 2. Swarm System (`src/utils/swarm/`)

### 2.1 Backend Detection & Registry (`backends/registry.ts`)

```typescript
detectAndGetBackend():
  Priority:
  1. Inside tmux     → TmuxBackend
  2. iTerm + it2     → ITermBackend  
  3. tmux available  → TmuxBackend (external)
  4. Error           → no suitable backend

isInProcessEnabled():
  // Feature gate + teammateModeSnapshot
  // Non-interactive sessions force in-process

getTeammateExecutor():
  → PaneBackendExecutor | InProcessBackend
```

### 2.2 Backends

| Backend | File | Description |
|---------|------|-------------|
| **TmuxBackend** | `TmuxBackend.ts` | Spawns teammates in tmux panes |
| **ITermBackend** | `ITermBackend.ts` | Spawns in iTerm2 tabs/splits |
| **InProcessBackend** | `InProcessBackend.ts` | Runs teammate in same process |
| **PaneBackendExecutor** | `PaneBackendExecutor.ts` | Common wrapper for pane-based backends |

### 2.3 Backend Interface

```typescript
interface TeammateExecutor {
  spawn(config: TeammateSpawnConfig): Promise<TeammateHandle>
  kill(handle: TeammateHandle): Promise<void>
  list(): TeammateHandle[]
}
```

### 2.4 Teammate Initialization (`teammateInit.ts`)

```typescript
// On teammate startup:
1. Register Stop hook (cleanup on parent exit)
2. Read team file for shared context
3. Apply permission rules for session destination:
   applyPermissionUpdate(session allow rules)
4. Register session hooks
5. Set up communication channels
```

### 2.5 Permission Synchronization

| File | Purpose |
|------|---------|
| `permissionSync.ts` | Sync permission state between leader and teammates |
| `leaderPermissionBridge.ts` | Bridge for leader's permission decisions |

When a teammate encounters a permission prompt, it can **bubble** the decision to the leader process.

### 2.6 Spawning (`spawnUtils.ts` + `spawnInProcess.ts`)

```typescript
spawnTeammate(config):
  → Detect backend
  → Build CLI flags (buildInheritedCliFlags)
  → Spawn in pane or in-process
  → Register task (InProcessTeammateTask or tracked pane)
  → Set up mailbox (first message)
  → Handle abort/cleanup
```

### 2.7 In-Process Runner (`inProcessRunner.ts`)

```typescript
// Runs teammate query loop in same Node process
// Uses separate AbortController for lifecycle
// Messages via pendingUserMessages queue
// UI cap: TEAMMATE_MESSAGES_UI_CAP = 50
```

### 2.8 Supporting Modules

| File | Purpose |
|------|---------|
| `constants.ts` | Team/session names, tmux socket, env vars |
| `detection.ts` | Environment detection (tmux, iTerm, etc.) |
| `teammatePromptAddendum.ts` | Extra prompt context for teammates |
| `teammateModel.ts` | Model selection for teammates |
| `teammateLayoutManager.ts` | Layout management for pane-based backends |
| `reconnection.ts` | Compute initial team context for session recovery |
| `teammateModeSnapshot.ts` | Snapshot teammate mode state |

---

## 3. Coordinator Mode (`src/coordinator/coordinatorMode.ts`)

### 3.1 Activation

```typescript
isCoordinatorMode():
  feature('COORDINATOR_MODE') && process.env.CLAUDE_CODE_COORDINATOR_MODE
  
matchSessionMode(transcript):
  // Aligns env with stored coordinator/normal mode from transcript
```

### 3.2 Architecture

**Single process, multiple worker agents** — the coordinator delegates work via `AgentTool` / `SendMessage` / `TaskStop` tools.

```
Coordinator (main thread)
    ├── Agent Worker 1 (AgentTool call)
    ├── Agent Worker 2 (AgentTool call)
    ├── Agent Worker N
    └── Communication via <task-notification> XML
```

### 3.3 Context Injection

```typescript
getCoordinatorUserContext():
  → Worker available tools list
  → MCP server names
  → Optional scratchpad directory description
  // Note: intentionally does not import filesystem permissions (avoid cycle)

getCoordinatorSystemPrompt():
  → Long system prompt describing:
     - Agent / SendMessage / TaskStop tool semantics
     - <task-notification> XML format
     - Workflow phases
     - Coordination patterns
```

### 3.4 Coordinator vs Swarm

| Aspect | Coordinator | Swarm |
|--------|------------|-------|
| Process model | Single process | Multiple processes/panes |
| Communication | In-process function calls | Mailbox / message queue |
| Hierarchy | Central coordinator + workers | Peer teammates |
| Backend | None (in-process only) | tmux / iTerm / in-process |
| Permission | Shared context | Synchronized via bridge |
| Activation | Env var + feature flag | Team commands |

---

## 4. Agent Spawning (Unified)

### 4.1 Spawn Multi-Agent (`src/tools/shared/spawnMultiAgent.ts`)

Shared by both AgentTool and team commands:

```typescript
spawnTeammate(config):
  1. Resolve backend (tmux/iTerm/in-process)
  2. Build inherited CLI flags:
     - Permission mode
     - Model
     - Session ID
     - Team name
     - Environment variables
  3. Execute spawn
  4. Register task
  5. Send initial message via mailbox
  6. Set up abort handler (kill pane on abort)
  7. Return TeammateHandle
```

### 4.2 CLI Flag Propagation

```typescript
buildInheritedCliFlags(config):
  → --permission-mode
  → --model
  → --session-id
  → --team-name
  → --agent-type
  → PLAN_MODE_REQUIRED env var
  → TEAMMATE_COMMAND env var
```

---

## 5. Team Communication

### 5.1 Message Flow (Pane-based)

```
Leader Process
    │
    ├── spawnTeammate → new tmux/iTerm pane
    │   └── Claude Code CLI with --team flags
    │
    ├── Mailbox (first message)
    │   └── Initial prompt for teammate
    │
    ├── Permission sync
    │   └── leaderPermissionBridge ←→ permissionSync
    │
    └── Task notifications
        └── Via AppState.tasks updates
```

### 5.2 Message Flow (In-process)

```
Leader Process
    │
    ├── InProcessTeammateTask state
    │   ├── pendingUserMessages queue
    │   ├── messages (UI mirror, capped at 50)
    │   └── currentTurnAbortController
    │
    ├── injectUserMessageToTeammate(agentId, message)
    │
    └── appendTeammateMessage(agentId, message)
```

---

## 6. Task Integration

### 6.1 Teammate → Task Mapping

```
Pane-based teammate → tracked via process management (no InProcessTeammateTask)
In-process teammate → InProcessTeammateTask in AppState.tasks
Local agent         → LocalAgentTask in AppState.tasks
Remote agent        → RemoteAgentTask in AppState.tasks
```

### 6.2 Kill Coordination

```
killInProcessTeammate(taskId):
  1. Set status to 'killed'
  2. Abort teammateAbortController
  3. Abort currentTurnAbortController
  4. Cleanup task state

Pane-based kill:
  1. Kill tmux/iTerm pane
  2. Process exits naturally
  3. Task state cleaned up
```

---

## 7. Multi-Agent Permission Model

### 7.1 Permission Inheritance

```
Leader (auto mode)
    │
    ├── Teammate inherits:
    │   ├── Permission mode (can be overridden per agent)
    │   ├── Allow rules for shared directories
    │   └── Deny rules from policy
    │
    └── Agent workers inherit:
        ├── Agent definition's permissionMode (or 'acceptEdits')
        └── Parent's deny rules
```

### 7.2 Permission Bubble

```
Teammate encounters permission prompt
    │
    ▼
permissionSync: Can this be auto-resolved?
    ├── Yes → resolve locally
    └── No → bubble to leader
         │
         ▼
    leaderPermissionBridge
         │
         ▼
    Leader's permission UI
         │
         ▼
    Decision flows back to teammate
```

---

## 8. Agent Tool Types

### 8.1 Built-in Agent Types (`src/tools/AgentTool/built-in/`)

Pre-defined agent personalities with specific system prompts, tool sets, and behaviors.

### 8.2 Custom Agent Definitions

```typescript
// From loadAgentsDir.ts:
AgentDefinition = {
  name: string
  description: string
  systemPrompt?: string
  permissionMode?: PermissionMode
  tools?: string[]          // allowed tool names
  requiredMcpServers?: string[]
  background?: boolean
  model?: string
}
```

### 8.3 Agent Resolution in AgentTool

```
AgentTool.call(input):
  1. Check if team_name → spawnTeammate path
  2. Check if fork → FORK_AGENT path
  3. Resolve from agentDefinitions:
     - Built-in agents (isBuiltInAgent)
     - Custom agents (isCustomAgent)
     - Plugin agents
  4. Validate against deny rules
  5. Check required MCP servers
  6. Determine sync vs async
  7. Execute
```
