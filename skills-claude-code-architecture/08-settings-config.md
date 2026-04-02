# Claude Code Architecture — 08 Settings & Configuration

## Trigger

Use this skill when you need to understand how Claude Code's settings system works, including multi-source settings merge, global/project config, MDM (Mobile Device Management), managed settings, validation, and the bootstrap state singleton.

---

## 1. Settings System (`src/utils/settings/`)

### 1.1 Settings Schema (`types.ts`)

```typescript
// SettingsJson — the full settings shape (validated by Zod)
export type SettingsJson = z.infer<typeof SettingsSchema>

// Key fields include:
{
  permissions: PermissionRule[]     // allow/deny rules
  hooks: HooksConfig               // pre/post tool hooks
  model: string                    // default model
  sandbox: SandboxConfig           // sandbox settings
  mcpMarketplace: MarketplaceConfig
  allowedMcpServers: string[]      // enterprise whitelist
  enabledPlugins: string[]         // plugin activation
  // ... many more enterprise and product fields
}
```

### 1.2 Setting Sources (`constants.ts`)

```typescript
type SettingSource = 'user' | 'project' | 'local' | 'flag' | 'policy'

// Priority (highest to lowest):
// 1. flag     — CLI flags
// 2. policy   — enterprise managed settings
// 3. local    — .claude/settings.local.json
// 4. project  — .claude/settings.json
// 5. user     — ~/.claude/settings.json
```

### 1.3 Settings Merge Pipeline (`settings.ts`)

```typescript
parseSettingsFile(path): SettingsJson
getSettings_DEPRECATED(): SettingsJson  // legacy, still widely used

// Multi-source merge:
getInitialSettings():
  1. Parse user settings (~/.claude/settings.json)
  2. Parse project settings (.claude/settings.json)
  3. Parse local settings (.claude/settings.local.json)
  4. Apply flag overrides
  5. Load managed file settings
  6. Load MDM settings (system policy)
  7. Merge with lodash mergeWith (arrays concatenated)
  8. filterInvalidPermissionRules
  9. Return merged + validation errors
```

### 1.4 Managed File Settings

```typescript
loadManagedFileSettings():
  → managed-settings.json (single file)
  → managed-settings.d/*.json (drop-in directory)
  → lodash mergeWith for combining
```

### 1.5 Settings Cache (`settingsCache.ts`)

```typescript
// Session-level cache to avoid re-reading disk on every access
resetSettingsCache():
  // Called when coworkPlugins toggle changes
  // Forces re-read on next access
```

### 1.6 Settings Change Detection (`changeDetector.ts`)

```typescript
settingsChangeDetector:
  // Watches settings files for changes
  // Triggers diff + apply pipeline
```

### 1.7 Validation (`validation.ts`)

```typescript
formatZodError(error): string
type SettingsWithErrors = { settings: SettingsJson; errors: ValidationError[] }

// MCP-specific validation:
mcpErrorMetadata: // error context for MCP scope issues
```

---

## 2. Global & Project Config (`src/utils/config.ts`)

### 2.1 Purpose

Distinct from settings — config stores **installation-level and cross-project user state**.

```typescript
type GlobalConfig = {
  theme: string
  accountInfo: AccountInfoShape
  projects: Record<string, ProjectConfig>
  // ... onboarding, history, etc.
}

type ProjectConfig = {
  lastSessionMetrics: SessionMetrics
  worktreeSessions: Record<string, string>
  remoteControlSpawnMode: string
  // ... per-project state
}
```

### 2.2 Storage

- Global config: `~/.claude/config.json` (home directory)
- Lock file support for concurrent access
- Read/write functions with error handling

### 2.3 Config vs Settings

| Aspect | Config (`config.ts`) | Settings (`settings/`) |
|--------|---------------------|----------------------|
| Scope | Installation / user state | Claude Code behavior & permissions |
| Location | `~/.claude/config.json` | Multiple files (user/project/local/managed) |
| Content | Theme, account, session metrics | Permissions, hooks, model, sandbox |
| Merge | Single file | Multi-source with priority |
| Enterprise | No special handling | MDM + managed settings |

### 2.4 Config Constants (`configConstants.ts`)

```typescript
EDITOR_MODES: string[]           // vim, emacs, etc.
NOTIFICATION_CHANNELS: string[]  // notification types
```

---

## 3. MDM Integration (`src/utils/settings/mdm/`)

### 3.1 Priority Order

```
First source wins:
1. Remote managed settings (server-pushed)
2. HKLM / plist (system-level registry/plist)
3. managed-settings.json (file-based)
4. HKCU (user-level registry)
```

### 3.2 Raw Read (`rawRead.ts`)

```typescript
startMdmRawRead():
  // Fires subprocess reads (plutil / reg query) EARLY
  // Runs in parallel with remaining ~135ms of imports
  // Called from main.tsx top-level side effect
```

### 3.3 MDM Settings (`settings.ts`)

```typescript
startMdmSettingsLoad(): void
ensureMdmSettingsLoaded(): Promise<void>
getMdmSettings(): MdmSettings

// Platform-specific:
getHkcuSettings(): // Windows HKCU registry
getMdmSettings():  // macOS plist / Windows HKLM
```

### 3.4 MDM Constants (`constants.ts`)

```typescript
// Registry keys (Windows):
HKLM_REGISTRY_PATH: string
HKCU_REGISTRY_PATH: string

// Plist paths (macOS):
MDM_PLIST_PATH: string
```

---

## 4. Bootstrap State (`src/bootstrap/state.ts`)

### 4.1 Purpose

Process-level singleton state — the **cross-module event bus and session root**.

### 4.2 State Shape

```typescript
type State = {
  // Session
  sessionId: string
  cwd: string
  projectRoot: string
  
  // Cost & Performance
  modelUsage: ModelUsage
  turnLevelHookDuration: number
  turnLevelToolDuration: number
  turnLevelClassifierDuration: number
  
  // OpenTelemetry
  meter: Meter
  logger: Logger
  tracer: Tracer
  
  // Hooks
  registeredHooks: RegisteredHooks  // SDK callback + PluginHookMatcher
  
  // Skills
  invokedSkills: Set<string>
  
  // Cron
  sessionCronTasks: CronTask[]
  
  // Mode
  isRemoteMode: boolean
  
  // Prompt Cache
  systemPromptSectionCache: Map<string, string>
  promptCacheOneHourLatch: boolean
  
  // Channels
  allowedChannels: ChannelEntry[]
}
```

### 4.3 Key Functions by Category

**Session:**
```typescript
getSessionId(): string
switchSession(newId): void
onSessionSwitch(callback): void
```

**Cost/Performance:**
```typescript
addToTotalCostState(cost): void
addToTurnClassifierDuration(ms): void
markPostCompaction(): void
```

**Model:**
```typescript
getMainLoopModelOverride(): string | undefined
setMainLoopModelOverride(model): void
getInitialMainLoopModel(): string
```

**Hooks:**
```typescript
registerHookCallbacks(hooks): void
clearRegisteredPluginHooks(): void
```

**UI State:**
```typescript
handlePlanModeTransition(newMode, oldMode): void
handleAutoModeTransition(newMode, oldMode): void
```

**Scroll Performance:**
```typescript
markScrollActivity(): void
waitForScrollIdle(): Promise<void>
```

### 4.4 Design Note

Comment in source: **"Do not pile more state into this file"** — it serves as a de facto cross-module event bus, but should be minimized.

---

## 5. Settings Write Protection

### 5.1 Internal Write Tracking (`internalWrites.ts`)

```typescript
// Marks writes as "internal" to prevent recursive triggers
// When settings.ts writes, changeDetector ignores the event
```

### 5.2 Plugin-Only Policy (`pluginOnlyPolicy.ts`)

```typescript
// Enterprise: only plugin-sourced settings are writable
// User/project settings locked down
```

### 5.3 Managed Path (`managedPath.ts`)

```typescript
// Resolves paths for managed settings:
// - managed-settings.json
// - managed-settings.d/ directory
// - Policy-specific root directories
```

---

## 6. Settings & Permissions Integration

```
settings.json (permissions field)
    │
    ▼
permissionsLoader.ts
    │ parse by SettingSource
    ▼
permissionSetup.ts
    │ loadAllPermissionRulesFromDisk
    ▼
ToolPermissionContext
    │ allowRules + denyRules + askRules
    ▼
Tool.checkPermissions()
```

---

## 7. Configuration Migration (`src/migrations/`)

Sequential migration scripts for model renames and config shape changes:

```
migrateFennecToOpus
  → migrateLegacyOpusToCurrent
    → migrateOpusToOpus1m
      → migrateSonnet1mToSonnet45
        → migrateSonnet45ToSonnet46
          → resetProToOpusDefault
            → migrateAutoUpdatesToSettings
              → migrateBypassPermissionsAcceptedToSettings
                → migrateEnableAllProjectMcpServersToSettings
                  → migrateReplBridgeEnabledToRemoteControlAtStartup
                    → resetAutoModeOptInForDefaultOffer
```

Each migration is idempotent and runs at startup.

---

## 8. Interconnection Map

```
bootstrap/state
    ├── flagSettingsPath → settings
    ├── getUseCoworkPlugins → settingsCache
    ├── allowedSettingSources → settings
    └── classifier durations → permissions

settings (merged)
    ├── → permissionsLoader → ToolPermissionContext
    ├── → pluginLoader → plugin discovery
    ├── → instrumentation → telemetry config
    └── → model resolution → model.ts

config.ts (GlobalConfig)
    ├── → theme → design system
    ├── → accountInfo → auth flows
    ├── → projectConfig → session metrics
    └── → onChangeAppState → disk persistence
```
