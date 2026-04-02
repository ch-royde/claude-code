# Claude Code Architecture — 04 Services Layer

## Trigger

Use this skill when you need to understand Claude Code's service layer, including the Anthropic API client, MCP protocol implementation, LSP integration, context compaction, analytics/telemetry, and OAuth authentication.

---

## 1. API Service (`src/services/api/`)

### 1.1 Client (`client.ts`)

`getAnthropicClient()` — factory with provider branching:

```
Provider resolution:
  OAuth refresh → API key → Bedrock credentials → Foundry → Vertex
  
Default headers:
  x-app, User-Agent, X-Claude-Code-Session-Id
  Optional: x-client-app, container/remote session headers
  
Features:
  - Proxy support (ANTHROPIC_CUSTOM_HEADERS, upstream proxy)
  - Bedrock credential refresh
  - CCR (Claude Code Remote) environment detection
```

### 1.2 Core API (`claude.ts`)

The **orchestration center** of the API layer — extremely large file.

**Responsibilities:**
- Beta Messages streaming requests
- System prompt + tool schema assembly (`toolToAPISchema`)
- Cache / effort / thinking / structured output beta headers
- Integration with `logging.ts`, `errors.ts`, `promptCacheBreakDetection.ts`, `withRetry.ts`
- Dynamic config via GrowthBook
- Microcompact integration (`compact/apiMicrocompact.js`)
- Claude.ai limits checking
- VCR (recording) support
- LSP initialization status injection

**Key Function:**
```typescript
queryModelWithStreaming(params: {
  messages, systemPrompt, tools, model, 
  thinkingConfig, effortLevel, taskBudget,
  // ... many more params
}): AsyncGenerator<StreamEvent>
```

### 1.3 Supporting Files

| File | Purpose |
|------|---------|
| `bootstrap.ts` | First-party API `GET /api/claude_cli/bootstrap` (OAuth or x-api-key), caches client data |
| `errors.ts` | API error classification and handling |
| `logging.ts` | Usage and error logging |
| `withRetry.ts` | Retry logic with backoff |
| `promptCacheBreakDetection.ts` | Detects when prompt cache is invalidated |
| `sessionIngress.ts` | Session ingress token management |
| `filesApi.ts` | File upload/download via API |
| `usage.ts` | Usage tracking and reporting |
| `referral.ts` | Referral/pass system |
| `grove.ts` | Grove API integration |

### 1.4 Call Pattern

```
Business code → getAnthropicClient() → claude.ts queryModelWithStreaming()
Bootstrap/analytics → axios/fetch + withOAuth401Retry
```

---

## 2. MCP Service (`src/services/mcp/`)

### 2.1 Configuration (`types.ts` + `config.ts`)

**Transport Types:** `stdio | sse | sse-ide | http | ws | sdk | claudeai-proxy`

**Config Schema (Zod):**
```typescript
McpServerConfig = StdioConfig | SSEConfig | HttpConfig | WsConfig | SdkConfig | ...
ScopedMcpServerConfig = McpServerConfig & {
  scope: 'local' | 'user' | 'project' | ...
  pluginSource?: string
}
```

**Config Merge:** global + project + managed + plugin + claude.ai configs
- `.mcp.json` atomic write
- CCR proxy URL + `unwrapCcrProxyUrl` for remote environments

### 2.2 Client (`client.ts`)

**Transport Stack:**
```
@modelcontextprotocol/sdk Client
  ├── StdioClientTransport (subprocess)
  ├── SSEClientTransport (server-sent events)
  ├── StreamableHTTPClientTransport (HTTP streaming)
  ├── WebSocketTransport (custom)
  ├── SdkControlClientTransport (SDK control plane)
  └── InProcessTransport (in-process MCP)
```

**JSON-RPC Operations:** tools, resources, prompts, `CallToolResultSchema`

**Elicitation:** `ElicitRequestSchema` → `runElicitationHooks` → UI handler

**Authentication:**
- `auth.ts`: `ClaudeAuthProvider`, `UnauthorizedError`, `wrapFetchWithStepUpDetection`
- Integrates with OAuth service + session ingress token

**Tool Adaptation:**
```typescript
// For each MCP server tool, create internal Tool instance:
fetchToolsForClient(connection) → tools.map(tool => ({
  ...MCPTool,               // base shell
  name: tool.name,
  mcpInfo: { server, ... },
  inputJSONSchema: tool.inputSchema,
  isConcurrencySafe: tool.annotations?.readOnlyHint,
  isReadOnly: tool.annotations?.readOnlyHint,
  isDestructive: tool.annotations?.destructiveHint,
  call: async (args, ctx, _, parent, onProgress) => {
    emit('mcp_progress', 'started')
    result = await callMCPToolWithUrlElicitationRetry(...)
    emit('completed' | 'failed')
    return { data: result.content, mcpMeta? }
  }
}))
```

### 2.3 Error Handling

| Error | Meaning |
|-------|---------|
| `McpAuthError` | Authentication failure |
| `McpToolCallError_*` | Tool execution error variants |
| `isMcpSessionExpiredError` | 404 + -32001 → clear cache + reconnect |

### 2.4 Other MCP Files

| File | Purpose |
|------|---------|
| `MCPConnectionManager.tsx` | UI connection lifecycle |
| `useManageMCPConnections.ts` | React hook for connection management |
| `channelPermissions.ts` | Channel-based permission control |
| `officialRegistry.ts` | Official MCP server registry |
| `oauthPort.ts` | OAuth port management |
| `xaaIdpLogin.ts` | Cross-app access IDP login |
| `elicitationHandler.ts` | Elicitation UI handler |
| `normalization.ts` | Tool name normalization |
| `vscodeSdkMcp.ts` | VS Code SDK MCP integration |
| `claudeai.ts` | Claude.ai MCP config fetching |

---

## 3. LSP Service (`src/services/lsp/`)

### 3.1 Architecture

```
LSPServerManager (singleton, lazy init)
  └── LSPServerInstance (per language server)
       └── LSPClient (vscode-jsonrpc + child_process.spawn)
            └── LSPDiagnosticRegistry (diagnostic aggregation)
```

### 3.2 Key Functions

| Function | Purpose |
|----------|---------|
| `getLspServerManager()` | Singleton accessor |
| `getInitializationStatus()` | Checked by `claude.ts` for API context injection |
| `isLspConnected()` | Connection status check |
| `waitForLspInitialization()` | Await full initialization |

### 3.3 LSPClient

```typescript
class LSPClient {
  initialize(): Promise<void>
  sendRequest(method, params): Promise<any>
  sendNotification(method, params): void
  onNotification(method, handler): void
  onRequest(method, handler): void
  stop(): Promise<void>
}
```

### 3.4 Passive Feedback

`passiveFeedback.ts`: Routes LSP notifications (like diagnostics) back as product signals.

---

## 4. Compact Service (`src/services/compact/`)

### 4.1 Core Compaction (`compact.ts`)

**Pipeline:**
```
1. Message grouping (grouping.js)
2. Compression prompt assembly (prompt.ts)
3. Model call (queryModelWithStreaming from api/claude.ts)
4. Pre/post compact hooks
5. Attachment & recovery budget (POST_COMPACT_* constants)
6. markPostCompaction (bootstrap/state)
7. Analytics logging
```

### 4.2 Compact Variants

| Module | Purpose |
|--------|---------|
| `compact.ts` | Full context compaction |
| `microCompact.ts` | API-level context management (cache edit pinning) |
| `apiMicrocompact.ts` | API beta integration for context management |
| `autoCompact.ts` | Automatic trigger based on token thresholds |
| `sessionMemoryCompact.ts` | Session memory specific compaction |
| `timeBasedMCConfig.ts` | Time-based microcompact configuration |

### 4.3 Supporting Files

| File | Purpose |
|------|---------|
| `postCompactCleanup.ts` | Cleanup after compaction |
| `compactWarningHook.ts` | Warning hook for compaction events |
| `compactWarningState.ts` | Warning state management |

### 4.4 Dependencies

Strong dependency on **api/claude.ts**. Triggers `notifyCompaction` which affects **promptCacheBreakDetection**.

---

## 5. Analytics Service (`src/services/analytics/`)

### 5.1 Core (`index.ts`)

```typescript
attachAnalyticsSink(sink): void
logEvent(event, metadata): void      // sync, queues before startup
logEventAsync(event, metadata): void  // async variant

// PII annotation type
type AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS = Record<string, unknown>
```

- `stripProtoFields`: Removes `_PROTO_*` fields (PII-dedicated channel)
- Events queue before sink attachment; flushed on startup

### 5.2 Sink & Sampling (`sink.ts`)

Aggregates multiple sinks, applies sampling (GrowthBook-configured), distributes events.

### 5.3 GrowthBook (`growthbook.ts`)

```typescript
initializeGrowthBook(): Promise<void>
refreshGrowthBookAfterAuthChange(): Promise<void>
getFeatureValue_CACHED_MAY_BE_STALE(key): any
// Exposure dedup, refresh listeners
```

### 5.4 Destinations

| File | Destination |
|------|------------|
| `datadog.ts` | Datadog metrics/logs |
| `firstPartyEventLogger.ts` | First-party event pipeline |
| `firstPartyEventLoggingExporter.ts` | Export layer for 1P events |
| `sinkKillswitch.ts` | Emergency sink disable |

---

## 6. OAuth Service (`src/services/oauth/`)

### 6.1 OAuthService Class

```typescript
class OAuthService {
  // PKCE flow (crypto.ts)
  // AuthCodeListener (local HTTP callback)
  // Authorization URL construction (client.ts)
  // Token exchange (exchangeCodeForTokens)
  // Profile fetch (fetchProfileInfo)
  // skipBrowserOpen option (SDK controls UI)
}
```

### 6.2 Files

| File | Purpose |
|------|---------|
| `index.ts` | Main OAuthService class |
| `auth-code-listener.ts` | Local HTTP server for OAuth redirect |
| `crypto.ts` | PKCE code challenge/verifier |
| `client.ts` | OAuth client configuration |
| `getOauthProfile.ts` | Profile information fetcher |

### 6.3 Integration

Works with `api/client.ts`, `utils/auth.ts`, and `constants/oauth.ts` for complete CLI login + token lifecycle.

---

## 7. Tips Service (`src/services/tips/`)

| File | Purpose |
|------|---------|
| `tipRegistry.ts` | Conditional tip definitions (settings, IDE, plugins, GrowthBook, referral, overage) |
| `tipScheduler.ts` | Display timing scheduler |
| `tipHistory.ts` | Last-shown tracking + session count |

---

## 8. Service Interconnection Map

```
API (client + claude.ts)
  ← Auth (OAuth + utils/auth)
  ← Rate limiting (claudeAiLimits)
  ← Experiments (GrowthBook)
  ← Compaction (compact service)
  ← Telemetry (analytics)
  ← MCP tool metadata
  ← LSP init status

MCP (client + config)
  ← OAuth step-up (OAuth/auth)
  ← Ingress token
  ← Analytics
  ← toolResultStorage (disk persistence)

Compact
  → Re-invokes model (claude.ts)
  → Notifies promptCacheBreakDetection

Analytics
  ← Almost every module calls logEvent
  ← GrowthBook configures sampling
```
