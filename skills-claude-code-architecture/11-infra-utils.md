# Claude Code Architecture — 11 Infrastructure & Utilities

## Trigger

Use this skill when you need to understand Claude Code's infrastructure layer, including the telemetry/OpenTelemetry pipeline, hook system, git operations, context building (system prompts + CLAUDE.md), remote bridge communication, and key utility modules.

---

## 1. Telemetry System (`src/utils/telemetry/`)

### 1.1 Bootstrap (`instrumentation.ts`)

```typescript
bootstrapTelemetry():
  1. Read OTEL env vars (including ant-prefixed mappings)
  2. Dynamically load appropriate exporters
  3. Configure Meter → bootstrap/state.meter
  4. Configure Logger → bootstrap/state.logger  
  5. Configure Tracer → bootstrap/state.tracer
  6. Variant branches: BigQuery, Perfetto, etc.
```

### 1.2 Diagnostic Logger (`logger.ts`)

```typescript
class ClaudeCodeDiagLogger {
  // Structured diagnostic logging
  // Separate from analytics (product) events
}
```

### 1.3 Session Tracing

| File | Purpose |
|------|---------|
| `sessionTracing.ts` | Session-level OpenTelemetry spans |
| `betaSessionTracing.ts` | Beta-feature session tracing |
| `perfettoTracing.ts` | Perfetto-format trace export |
| `events.ts` | Trace event definitions |

### 1.4 Component-Specific Telemetry

| File | Purpose |
|------|---------|
| `pluginTelemetry.ts` | Plugin load/error events |
| `skillLoadedEvent.ts` | Skill loading events |

---

## 2. Hook System (`src/utils/hooks/`)

### 2.1 Architecture

```
Hook Sources:
  ├── Settings (user/project/local)
  ├── Plugins (loadPluginHooks)
  ├── Skills (frontmatter hooks)
  ├── SDK callbacks (registerHookCallbacks)
  └── Session hooks (addFunctionHook)
         │
         ▼
hooksConfigManager.ts (merge all sources)
         │
         ▼
bootstrap/state.registeredHooks
         │
         ▼
Hook Execution Pipeline
```

### 2.2 Hook Events

Defined in `hookEvents.ts`:

| Event | When |
|-------|------|
| `PreToolUse` | Before tool execution |
| `PostToolUse` | After tool execution |
| `PermissionRequest` | When permission is needed |
| `PermissionDenied` | When permission is denied |
| `PreSampling` | Before model API call |
| `PostSampling` | After model API call |
| `SessionStart` | When session begins |
| `ConfigChange` | When config changes |
| `Stop` | When tool wants to stop |

### 2.3 Hook Config Manager (`hooksConfigManager.ts`)

```typescript
getHookEventMetadata(event):
  // Returns matcher fields, descriptions
  // Used for hook validation and documentation

mergeHookConfigs():
  // Combines settings hooks + plugin hooks + registered hooks
  // Produces immutable snapshot
```

### 2.4 Hook Execution

| File | Executes |
|------|----------|
| `execPromptHook.ts` | Prompt-type hooks (inject text) |
| `execAgentHook.ts` | Agent-type hooks (modify agent behavior) |
| `execHttpHook.ts` | HTTP-type hooks (external calls + SSRF guard) |

### 2.5 Advanced Hook Features

| File | Purpose |
|------|---------|
| `AsyncHookRegistry.ts` | Async hook registration and execution |
| `postSamplingHooks.ts` | Post-sampling processing hooks |
| `registerSkillHooks.ts` | Skill frontmatter hook registration |
| `registerFrontmatterHooks.ts` | Generic frontmatter hook registration |
| `hooksConfigSnapshot.ts` | Immutable snapshot for execution paths |

---

## 3. Git Operations

### 3.1 High-Level API (`src/utils/git.ts`)

```typescript
// All via git subprocess (execFileNoThrow):
findGitRoot(cwd): string | null     // LRU memoized
getBranch(): string
getIsGit(): boolean
getRemote(): string
getGitStatus(): GitStatus
getWorktreeCount(): number
```

### 3.2 Low-Level Git (`src/utils/git/`)

| File | Purpose |
|------|---------|
| `gitFilesystem.ts` | **No subprocess** — reads .git/ directly (HEAD, packed-refs, worktree gitdir) |
| `gitignore.ts` | Ignore rule parsing (`isPathGitignored` for skill loading) |
| `gitConfigParser.ts` | Git config file value parser |

### 3.3 GitHeadWatcher (`gitFilesystem.ts`)

```typescript
class GitHeadWatcher {
  // Watches .git/HEAD for branch changes
  // No subprocess overhead
  // Used for real-time branch tracking
}
```

---

## 4. Context Building

### 4.1 Model Context (`src/context.ts`)

**Purpose:** Builds the context injected into system/user prompts for the model.

```typescript
getGitStatus():
  // Memoized git status:
  // - branch name
  // - status output
  // - recent log (truncated at 2k chars)
  // Used in system prompt

getSystemContext():
  // Optional git snapshot
  // Cache breaker injection (feature-gated)

getUserContext():
  // CLAUDE.md content (getClaudeMds + memory files)
  // setCachedClaudeMdContent (for classifier)
  // Current date
```

### 4.2 System Prompts (`src/constants/prompts.ts`)

**Central assembly point** for all system prompt sections:

```typescript
getSystemPrompt(tools, model):
  → systemPromptSections.ts (resolveSystemPromptSections)
  → SYSTEM_PROMPT_DYNAMIC_BOUNDARY (cache split marker)
  → Tool name constants
  → getSkillToolCommands() (skill injections)
  → MCP connection descriptions
  → Scratchpad instructions
  → REPL-specific sections
  → Feature-gated sections (compact, kairos, skill search)
  → Output style instructions
  → Cyber risk instructions
```

**Cache Split:** `SYSTEM_PROMPT_DYNAMIC_BOUNDARY` marks where the static (cacheable) prompt ends and dynamic content begins — critical for prompt cache optimization in `api/claude.ts`.

### 4.3 React UI Contexts (`src/context/`)

**Not model context** — these are React contexts for terminal UI:

| File | Purpose |
|------|---------|
| `modalContext.tsx` | Modal dialog state |
| `mailbox.tsx` | Message mailbox |
| `overlayContext.tsx` | Overlay/popover state |
| `voice.tsx` | Voice input context |
| `fpsMetrics.tsx` | FPS performance tracking |

---

## 5. Remote Bridge (`src/bridge/`)

### 5.1 Architecture

```
Local CLI (bridge client)
    │
    ├── OAuth authentication
    ├── POST /sessions → create session
    ├── POST /bridge → exchange for worker_jwt
    │
    ▼
Remote Worker (bridge server)
    │
    ├── SSE transport (real-time events)
    ├── JWT refresh cycle
    ├── Permission callbacks
    └── Session state sync
```

### 5.2 Core Files

| File | Purpose |
|------|---------|
| `remoteBridgeCore.ts` | **Env-less path**: OAuth → session → bridge → JWT → SSE transport |
| `replBridge.ts` | REPL bridge setup |
| `replBridgeTransport.ts` | Transport for REPL mode |
| `initReplBridge.ts` | Bridge initialization |
| `bridgeApi.ts` | HTTP API wrappers |
| `codeSessionApi.ts` | Session CRUD API |

### 5.3 Communication

| File | Purpose |
|------|---------|
| `bridgeMessaging.ts` | Message format and handling |
| `bridgePermissionCallbacks.ts` | Permission UI ↔ server alignment |
| `pollConfig.ts` | Polling layer (env mode) |

### 5.4 Security & State

| File | Purpose |
|------|---------|
| `jwtUtils.ts` | JWT parsing and refresh |
| `flushGate.ts` | Gate for message flush ordering |
| `trustedDevice.ts` | Device trust management |
| `sessionRunner.ts` | Session lifecycle runner |

### 5.5 Transport Selection

```typescript
createV2ReplTransport(url):
  → SSE for real-time events
  → HTTP POST for commands
  → JWT-authenticated requests
  → Keepalive management
```

---

## 6. Key Utility Modules

### 6.1 Model Management (`src/utils/model/`)

| File | Purpose |
|------|---------|
| `model.ts` | Main loop model resolution (priority: override > env > settings) |
| `providers.ts` | API provider detection (firstParty / Bedrock / Foundry / Vertex) |
| `modelStrings.ts` | Display names and configs |
| `configs.ts` | Model configurations |
| `antModels.ts` | Internal model definitions |
| `modelAllowlist.ts` | Available model whitelist |
| `validateModel.ts` | Model string validation |
| `deprecation.ts` | Deprecation warnings |
| `modelCapabilities.ts` | Capability queries (thinking, vision, etc.) |
| `check1mAccess.ts` | 1M context access check |
| `agent.ts` | Sub-agent model selection |
| `bedrock.ts` | Bedrock-specific model handling |

### 6.2 Message Utilities (`src/utils/messages/`)

Message construction helpers: `createSystemMessage`, `createUserMessage`, etc.

### 6.3 File Operations

| File | Purpose |
|------|---------|
| `fsOperations.ts` | `getFsImplementation`, `safeResolvePath` |
| `fileStateCache.ts` | Track read files + mtimes for dirty-read detection |
| `toolResultStorage.ts` | Persist large tool results to disk |
| `filePersistence/` | File-based persistence utilities |

### 6.4 Process & Shell

| File | Purpose |
|------|---------|
| `Shell.ts` | `setCwd`, shell execution utilities |
| `process.ts` | `peekForStdinData`, `writeToStderr` |
| `earlyInput.ts` | Capture early stdin before UI ready |
| `gracefulShutdown.ts` | Cleanup on exit |
| `cleanupRegistry.ts` | Registered cleanup handlers |

### 6.5 Session Management

| File | Purpose |
|------|---------|
| `sessionStorage.ts` | Session ID, transcript save/load, title caching |
| `sessionRestore.ts` | Process resumed conversation data |
| `conversationRecovery.ts` | Load conversation for resume |
| `concurrentSessions.ts` | Track and limit concurrent sessions |

### 6.6 Security

| File | Purpose |
|------|---------|
| `secureStorage/` | Keychain access (macOS) for credentials |
| `auth.ts` | Subscription type, credential validation |
| `sessionIngressAuth.ts` | Session ingress token management |

### 6.7 Performance

| File | Purpose |
|------|---------|
| `startupProfiler.ts` | Startup timing checkpoints |
| `fpsTracker.ts` | Frame rate monitoring |
| `context.ts` (utils) | `getContextWindowForModel`, `has1mContext` |

---

## 7. Constants (`src/constants/`)

| File | Content |
|------|---------|
| `prompts.ts` | System prompt assembly (see section 4.2) |
| `oauth.ts` | OAuth configuration |
| `product.ts` | Product URLs and names |
| `querySource.ts` | Query source identifiers |
| `tools.ts` | Tool name constants |
| `toolLimits.ts` | Tool-specific limits |
| `apiLimits.ts` | API rate limits and thresholds |
| `messages.ts` | Standard message templates |
| `outputStyles.ts` | Output formatting styles |
| `cyberRiskInstruction.ts` | Security instruction text |

---

## 8. Module Interconnection Summary

```
bootstrap/state (singleton)
    ├── ← telemetry (meter, logger, tracer)
    ├── ← hooks (registeredHooks)
    ├── ← skills (invokedSkills)
    ├── ← model (mainLoopModelOverride)
    ├── ← sessions (sessionId, cwd)
    └── → consumed by permissions, settings, plugins, analytics

context.ts (model context)
    ├── ← git.ts (status snapshot)
    ├── ← CLAUDE.md files
    └── → api layer + prompts.ts

bridge (remote)
    ├── ← OAuth (authentication)
    ├── ← transport (SSE/WS)
    ├── ← permissions (callbacks)
    └── → remote session management

hooks
    ├── ← settings + plugins + skills + SDK
    ├── → permissions (PreToolUse, PermissionRequest)
    ├── → query loop (Stop hook)
    └── → compact (pre/post compact)
```
