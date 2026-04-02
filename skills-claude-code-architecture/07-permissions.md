# Claude Code Architecture — 07 Permission System

## Trigger

Use this skill when you need to understand how Claude Code's permission system works, including permission modes, rules, classifiers, denial tracking, enterprise policy enforcement, and how tools check permissions.

---

## 1. Type Foundation (`src/types/permissions.ts`)

### 1.1 Purpose

The **type-only header** that breaks circular dependencies: `permissions ↔ Tool ↔ settings`.

### 1.2 Key Types

```typescript
// Permission modes
type ExternalPermissionMode = 'plan' | 'default' | 'acceptEdits' | 'bypassPermissions'
type InternalPermissionMode = 'plan' | 'auto' | 'acceptEdits' | 'bypassPermissions'
// + 'bubble' (feature-gated)
// + 'yolo' (feature('TRANSCRIPT_CLASSIFIER'))

// Permission result algebra
type PermissionResult = 
  | { behavior: 'allow'; updatedInput?: any }
  | { behavior: 'ask'; message?: string }
  | { behavior: 'deny'; message?: string }
  | { behavior: 'passthrough'; message?: string; suggestions?: Suggestion[] }

type PermissionDecisionReason = 
  'rule' | 'mode' | 'hook' | 'classifier' | 'safetyCheck' | 'default' | ...

// Context carried through the session
type ToolPermissionContext = {
  mode: InternalPermissionMode
  allowRules: Map<string, PermissionRuleValue[]>
  denyRules: Map<string, PermissionRuleValue[]>
  askRules: Map<string, PermissionRuleValue[]>
}
```

### 1.3 Additional Types

- `PermissionRule` / `PermissionUpdate` / `PermissionDecision`
- `Classifier` / `YoloClassifier` related types
- `PermissionExplanation` for user-facing risk explanations

---

## 2. Permission Modes (`src/utils/permissions/PermissionMode.ts`)

### 2.1 Mode Definitions

```typescript
export const PERMISSION_MODES = {
  plan:              { displayName: 'Plan', color: 'blue' },
  auto:              { displayName: 'Default', color: 'green' },  // maps to 'default' externally
  acceptEdits:       { displayName: 'Accept Edits', color: 'yellow' },
  bypassPermissions: { displayName: 'YOLO', color: 'red' },
}
```

### 2.2 Conversion

```typescript
toExternalPermissionMode(internal: InternalPermissionMode): ExternalPermissionMode
permissionModeFromString(str: string): InternalPermissionMode
// 'auto' ↔ 'default' mapping
```

---

## 3. Permission Setup (`src/utils/permissions/permissionSetup.ts`)

### 3.1 Context Assembly

```typescript
// Load from all sources:
loadAllPermissionRulesFromDisk():
  → user settings permissions
  → project settings permissions  
  → local settings permissions
  → flag/policy settings permissions

applyPermissionRulesToPermissionContext(rules, context):
  → populate allowRules, denyRules, askRules maps
```

### 3.2 Mode Transitions

```typescript
handlePlanModeTransition(newMode, oldMode)
handleAutoModeTransition(newMode, oldMode)
// Coordinate with bootstrap/state
```

### 3.3 Dangerous Rule Detection

```typescript
isDangerousBashPermission(rule): boolean
isDangerousPowerShellPermission(rule): boolean
// Prevents auto mode from bypassing classifiers via overly broad rules
```

---

## 4. Permission Judgment (`src/utils/permissions/permissions.ts`)

### 4.1 Main Decision Path

The **largest file** in the permission system — integrates:

```
Tool.checkPermissions(input)
    │
    ▼
getAllowRules(toolName, context)
    │ if match → allow
    │ else ↓
    ▼
Check deny rules → deny
    │ else ↓
    ▼
Check mode:
    ├── plan → ask
    ├── acceptEdits → allow (for file tools)
    ├── bypassPermissions → allow
    └── auto → classifier decision
         │
         ▼
    bashClassifier / yoloClassifier
         │ if confident → allow/deny
         │ else → denialTracking fallback
         │
         ▼
    shouldFallbackToPrompting? → ask (user prompt)
```

### 4.2 Permission Request Message

```typescript
createPermissionRequestMessage(tool, input, decision): Message
// Formats the permission dialog for user interaction
```

### 4.3 Integrations

- **Hooks:** `executePermissionRequestHooks`, PreToolUse hooks can override decisions
- **MCP tool names:** Normalized for rule matching (`mcp__server__tool`)
- **Sandbox:** Sandbox context affects permission requirements
- **Analytics:** Permission decisions are logged

---

## 5. Denial Tracking (`src/utils/permissions/denialTracking.ts`)

### 5.1 State Machine

```typescript
type DenialTrackingState = {
  consecutiveDenials: number  // resets on allow
  totalDenials: number        // never resets
}

// Thresholds:
const CONSECUTIVE_DENIAL_THRESHOLD = 3
const TOTAL_DENIAL_THRESHOLD = 20
```

### 5.2 Fallback Logic

```typescript
shouldFallbackToPrompting(state): boolean
// After 3 consecutive or 20 total classifier denials,
// fall back to human prompting to prevent classifier loops
```

---

## 6. Rule System

### 6.1 Rule Loading (`permissionsLoader.ts`)

```typescript
// Sources (by priority):
SettingSource.user    → ~/.claude/settings.json permissions
SettingSource.project → .claude/settings.json permissions  
SettingSource.local   → .claude/settings.local.json permissions
SettingSource.flag    → CLI flag permissions
SettingSource.policy  → managed/enterprise permissions

shouldAllowManagedPermissionRulesOnly():
  // When true, only policy-source rules are effective
  // Used for enterprise lockdown
```

### 6.2 Rule Parsing (`permissionRuleParser.ts`)

```typescript
parsePermissionRule(str): PermissionRuleValue
// Converts rule strings like "Bash(npm install *)" to structured values
```

### 6.3 Rule Updates (`PermissionUpdate.ts`)

```typescript
applyPermissionUpdate(update, context): ToolPermissionContext
persistPermissionUpdates(updates): void
// Add/remove/modify rules + directory additions + mode changes
```

---

## 7. Classifiers

### 7.1 Bash Classifier (`bashClassifier.ts`)

Feature-gated (`TRANSCRIPT_CLASSIFIER`). Classifies shell commands as safe/unsafe using LLM calls.

### 7.2 Yolo Classifier (`yoloClassifier.ts`)

Aggressive classifier for `bypassPermissions` mode.

### 7.3 Classifier Decision (`classifierDecision.ts`)

```typescript
// Maps classifier output to PermissionResult
// Tracks duration via bootstrap/state addToTurnClassifierDuration
```

### 7.4 Auto Mode State (`autoModeState.ts`)

Feature-gated state management for auto/default permission mode.

---

## 8. Safety & Validation

### 8.1 Filesystem Safety (`filesystem.ts` + `pathValidation.ts`)

```typescript
// Checks:
- Workspace scope (working directory boundaries)
- Sensitive paths (credentials, keys, etc.)
- UNC paths (Windows network paths)
- Device paths
```

### 8.2 Dangerous Patterns (`dangerousPatterns.ts`)

```typescript
// Known dangerous command patterns:
- rm -rf /
- chmod 777
- curl | sh
- dd if=/dev/zero
// etc.
```

### 8.3 Shell Rule Matching (`shellRuleMatching.ts`)

```typescript
// Matches shell commands against permission rules
// Handles compound commands, pipes, redirections
```

---

## 9. Supporting Modules

| File | Purpose |
|------|---------|
| `permissionExplainer.ts` | Human-readable risk explanations |
| `getNextPermissionMode.ts` | Mode switching sequence logic |
| `shadowedRuleDetection.ts` | Detects when rules are shadowed/overridden |
| `bypassPermissionsKillswitch.ts` | Emergency stop for bypass mode |

---

## 10. Permission Flow Diagram

```
Tool.call() invoked
    │
    ▼
Tool.validateInput(input)
    │ (pre-permission validation)
    ▼
Tool.checkPermissions(input, context)
    │
    ├── Returns { behavior: 'allow' }  → proceed to execution
    ├── Returns { behavior: 'deny' }   → reject with message
    ├── Returns { behavior: 'ask' }    → prompt user
    │       │
    │       ▼
    │   User decision
    │       ├── Allow (once) → proceed
    │       ├── Allow (always) → add rule + proceed  
    │       └── Deny → reject
    │
    └── Returns { behavior: 'passthrough' }
            │
            ▼
        Main permission pipeline:
            1. Check allow rules
            2. Check deny rules
            3. Check mode (plan/auto/acceptEdits/bypass)
            4. If auto: run classifier
            5. Denial tracking fallback
            6. Final decision
```

---

## 11. Enterprise Integration

```typescript
// Policy enforcement:
policySettings → shouldAllowManagedPermissionRulesOnly()
  → Only policy-source rules effective
  → Blocks user-editable permission prompts

// MDM (Mobile Device Management):
MDM settings → permission mode restrictions
  → Can force specific modes
  → Can disable certain capabilities

// Remote managed settings:
refreshRemoteManagedSettings() → updated policy rules
```
