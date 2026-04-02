# Claude Code Architecture — 05 CLI & Command System

## Trigger

Use this skill when you need to understand how Claude Code's CLI entrypoints work, how commands are registered and dispatched, the command type system, and how different entry modes (CLI, MCP server, SDK) are bootstrapped.

---

## 1. CLI Bootstrap (`src/entrypoints/cli.tsx`)

### 1.1 Architecture: Router + Startup Cost Optimizer

The outermost process entry — `void main()` executes immediately.

**Strategy:** Minimize module loading via fast paths and dynamic imports.

### 1.2 Fast Paths (Zero Imports)

```typescript
// --version/-v: Only prints MACRO.VERSION (build-time inlined)
if (args[0] === '--version') {
  console.log(`${MACRO.VERSION} (Claude Code)`)
  return
}
```

### 1.3 Branch Routing

After the fast path, `cli.tsx` dynamically imports only what each branch needs:

| Branch | Condition | Loaded Module |
|--------|-----------|--------------|
| `--dump-system-prompt` | `feature('DUMP_SYSTEM_PROMPT')` | `constants/prompts.js` |
| `--claude-in-chrome-mcp` | `argv[2]` match | `claudeInChrome/mcpServer.js` |
| `--chrome-native-host` | `argv[2]` match | `claudeInChrome/nativeHost.js` |
| `--computer-use-mcp` | `argv[2]` match | `computerUse/mcpServer.js` |
| `--daemon-worker` | `argv[2]` match | worker module |
| Bridge commands | `remote-control\|rc\|remote\|sync\|bridge` | bridge modules |
| `daemon` | argv match | daemon module |
| `ps\|logs\|attach\|kill` | process management | respective modules |
| `--bg` | background mode | background runner |
| `new\|list\|reply` | templates | template modules |
| `--update`/`--upgrade` | auto-update | corrects to `update` subcommand |
| `--bare` | minimal mode | sets `CLAUDE_CODE_SIMPLE` env |
| **Default** | everything else | `main.js` → `cliMain()` |

### 1.4 Environment Setup

```typescript
// Before any routing:
process.env.COREPACK_ENABLE_AUTO_PIN = '0'  // bugfix
if (CLAUDE_CODE_REMOTE) {
  process.env.NODE_OPTIONS += '--max-old-space-size=8192'  // 16GB containers
}
if (feature('ABLATION_BASELINE') && ABLATION_ENV) {
  // Set CLAUDE_CODE_SIMPLE, DISABLE_THINKING, DISABLE_COMPACT, etc.
}
```

---

## 2. Full Initialization (`src/entrypoints/init.ts`)

### 2.1 Memoized Singleton

```typescript
export const init = memoize(async () => { ... })
```

Called when the main flow needs full capabilities (not called by worker/bridge fast paths).

### 2.2 Initialization Stages

```
1. enableConfigs()
2. applySafeConfigEnvironmentVariables() (security subset)
3. applyExtraCACertsFromConfig() (before TLS)
4. setupGracefulShutdown()
5. Async: 1P logging + GrowthBook refresh
6. OAuth account info completion
7. JetBrains detection
8. detectCurrentRepository
9. Remote managed settings / policy limits (loading promises)
10. configureGlobalMTLS, configureGlobalAgents, preconnectAnthropicApi
11. CCR remote: upstreamproxy lazy load + subprocessEnv
12. Windows: setShellIfWindows
13. registerCleanup (LSP, swarm teams, etc.)
14. Scratchpad directory
15. Diagnostic logging
```

### 2.3 Error Handling

- `ConfigParseError` in non-interactive → stderr + exit
- Otherwise → dynamic `InvalidConfigDialog` (Ink UI)

### 2.4 Telemetry

`initializeTelemetryAfterTrust()`: Called after trust dialog accepted. Remote settings path: `waitForRemoteManagedSettingsToLoad` → `applyConfigEnvironmentVariables` → `doInitializeTelemetry()`.

---

## 3. MCP Server Entry (`src/entrypoints/mcp.ts`)

Exposes Claude Code as an MCP Server via stdio transport:

```typescript
// ListTools: Uses same getTools(emptyPermissionContext)
// schema via zodToJsonSchema; output schema only if root is 'object'

// CallTool: Synthetic ToolUseContext (isNonInteractiveSession: true)
//   → findToolByName → validate → call
//   → success: text or jsonStringify
//   → error: getErrorParts with isError flag
```

**Key:** Reuses the same Tool registry as the CLI, but with simplified permission/session context.

---

## 4. SDK Entry (`src/entrypoints/sdk/`)

### 4.1 Schema Layer

| File | Purpose |
|------|---------|
| `coreSchemas.ts` | Lazy Zod schemas: usage, output format, thinking config, settings |
| `coreTypes.ts` | Re-exported generated types, sandbox types, `HOOK_EVENTS`, `EXIT_REASONS` |
| `controlSchemas.ts` | Control plane: `initialize`, `interrupt`, JSON protocol fields |

### 4.2 Agent SDK Types (`agentSdkTypes.ts`)

Consumer/builder types, `tool()` factory, control types for bridge.

**Pattern:** Schema single source of truth (core) + control protocol (control) separation. Aligns with `cli/structuredIO.ts` / `RemoteIO` NDJSON messages.

---

## 5. Structured IO (`src/cli/`)

### 5.1 Core Files

| File | Purpose |
|------|---------|
| `structuredIO.ts` | SDK/headless stdin/stdout protocol (permissions, hooks, elicitation, session metadata) |
| `remoteIO.ts` | `RemoteIO extends StructuredIO` — URL-based transport selection, ingress token, keepalive |
| `ndjsonSafeStringify.ts` | Safe NDJSON serialization |
| `print.ts` | Output formatting utilities |
| `exit.ts` | Exit semantics and cleanup |

### 5.2 Transports (`cli/transports/`)

| Transport | Description |
|-----------|-------------|
| `WebSocketTransport` | Full-duplex WebSocket |
| `SSETransport` | Server-Sent Events (read) + HTTP POST (write) |
| `HybridTransport` | Read via WS + **serial batch HTTP POST** write (avoids Firestore write conflicts) |
| `SerialBatchEventUploader` | Batched event upload with backpressure/retry |
| `WorkerStateUploader` | Worker state synchronization |
| `ccrClient` | CCR client transport |
| `transportUtils` | `getTransportForUrl` factory |

### 5.3 Handlers (`cli/handlers/`)

| Handler | Purpose |
|---------|---------|
| `agents.ts` | List agent definitions |
| `auth.ts` | Authentication handling |
| `mcp.tsx` | MCP management (non-interactive) |
| `plugins.ts` | Plugin management |
| `autoMode.ts` | Auto-mode configuration |
| `util.tsx` | Utility handlers |

---

## 6. Command Registration (`src/commands.ts`)

### 6.1 Command Types

```typescript
// From src/types/command.ts:
type CommandType = 'prompt' | 'local' | 'local-jsx'

// prompt: Goes to model as context injection
// local: Async pure function, returns data
// local-jsx: Returns React node + onDone callback
```

### 6.2 Registration Pipeline

```typescript
COMMANDS() = memoize(() => [
  // Static imports for common commands
  // Conditional requires for feature-gated commands
  // INTERNAL_ONLY_COMMANDS for ant build
])

getCommands(cwd) = loadAllCommands(cwd):
  → skills commands + plugin commands + workflow commands + COMMANDS()
  → filter by meetsAvailabilityRequirement × isCommandEnabled
  → dynamic skills dedup + insertion order (before first built-in)
  
clearCommandMemoizationCaches() / clearCommandsCache()
  → invalidates all memo layers (including skill index)
```

### 6.3 Skill-Related Command Helpers

```typescript
getSkillToolCommands()       // type: prompt, loadedFrom filter
getSlashCommandToolSkills()  // with hasUserSpecifiedDescription
getMcpSkillCommands()        // MCP_SKILLS gate + MCP source filter
```

### 6.4 90+ Built-in Commands

Organized by directory in `src/commands/`:

| Category | Commands |
|----------|---------|
| Session | `compact`, `resume`, `session`, `rename`, `share`, `export` |
| Auth | `login`, `logout`, `oauth-refresh` |
| Model | `model`, `effort`, `fast` |
| Tools | `mcp`, `plugin`, `skills`, `agents` |
| Code | `review`, `diff`, `branch`, `pr_comments`, `autofix-pr` |
| System | `doctor`, `config`, `env`, `permissions`, `privacy-settings` |
| UI | `theme`, `color`, `output-style`, `vim`, `keybindings` |
| Tasks | `tasks`, `plan` |
| Navigation | `add-dir`, `context`, `files` |
| Misc | `cost`, `usage`, `stats`, `help`, `exit`, `clear` |
| Advanced | `teleport`, `remote-setup`, `bridge`, `desktop`, `mobile` |
| Internal | `ant-trace`, `debug-tool-call`, `heapdump`, `perf-issue`, `mock-limits` |

---

## 7. Command Implementation Examples

### 7.1 `/compact` (`src/commands/compact/`)

```
index.ts: type='local', DISABLE_COMPACT env check
compact.ts:
  1. getMessagesAfterCompactBoundary
  2. No args → session memory compaction
  3. Optional reactive compact
  4. microcompactMessages + compactConversation (services/compact/*)
  5. Pre/post hooks
  6. markPostCompaction + notifyCompaction
  7. runPostCompactCleanup
  8. Return { type: 'compact', compactionResult }
```

### 7.2 `/mcp` (`src/commands/mcp/`)

```
index.ts: type='local-jsx', immediate=true
mcp.tsx:
  Sub-commands:
  - no-redirect → MCPSettings component
  - reconnect <name> → MCPReconnect component
  - enable|disable [server|all] → MCPToggle component
  - Base /mcp (ant build) → may redirect to PluginSettings
```

### 7.3 `/review` (`src/commands/review.ts`)

```
review: type='prompt', injects local PR review guidance (gh pr list/view/diff)
ultrareview: type='local-jsx', isUltrareviewEnabled() gate, separate remote/web path
```

### 7.4 `/doctor` (`src/commands/doctor/`)

```
index.ts: type='local-jsx', DISABLE_DOCTOR_COMMAND gate
doctor.tsx: Mounts src/screens/Doctor.js
  → getDoctorDiagnostic
  → checkContextWarnings
  → dist tag version checks
  → agent/MCP/plugin error aggregation
  → Pane layout + PressEnterToContinue
```

---

## 8. Protocol Decoupling Pattern

```
┌─────────────┐    ┌──────────────┐    ┌──────────────┐
│ Terminal UI  │    │ SDK/Headless │    │  MCP Server  │
│ (Ink/React)  │    │ (NDJSON)     │    │ (stdio)      │
└──────┬───────┘    └──────┬───────┘    └──────┬───────┘
       │                   │                   │
       └───────────────────┼───────────────────┘
                           │
                    ┌──────▼──────┐
                    │ Domain Logic │
                    │ (tools,      │
                    │  commands,   │
                    │  query loop) │
                    └─────────────┘
```

All three entry points share the same tool registry, command system, and query loop — only the I/O shell differs.
