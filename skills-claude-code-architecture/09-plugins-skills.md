# Claude Code Architecture — 09 Plugin & Skill System

## Trigger

Use this skill when you need to understand how Claude Code's plugin system and skill system work, including plugin loading, marketplace integration, skill discovery, hot-reload, and how they integrate with commands/hooks/tools.

---

## 1. Plugin System Overview

### 1.1 Two Layers

```
src/plugins/           — Built-in plugin registry (minimal)
src/utils/plugins/     — Full plugin infrastructure (44 files)
```

### 1.2 Plugin Lifecycle

```
Discovery → Validation → Loading → Registration → Execution
    │           │            │           │            │
    ▼           ▼            ▼           ▼            ▼
Marketplace  schema.ts   pluginLoader  hooks/cmds  runtime
 + dirs     + validate    + cache      + agents    calls
```

---

## 2. Built-in Plugins (`src/plugins/`)

### 2.1 Registry (`builtinPlugins.ts`)

```typescript
registerBuiltinPlugin(plugin): void
getBuiltinPlugins(): LoadedPlugin[]
// Reads getSettings_DEPRECATED().enabledPlugins
// Built-in ID format: `name@builtin`
```

### 2.2 Bundled Index (`bundled/index.ts`)

Entry point for startup registration of built-in plugins. Called from init flow.

---

## 3. Plugin Infrastructure (`src/utils/plugins/`)

### 3.1 Plugin Loader (`pluginLoader.ts`)

**Discovery Sources:**
```
1. Marketplace manifest (official registry)
2. --plugin-dir CLI flag (getInlinePlugins from bootstrap/state)
3. Settings enabledPlugins list
4. Project-local .claude/plugins/
```

**Loading Pipeline:**
```typescript
loadAllPlugins():
  → Discover from all sources
  → Validate plugin.json (validatePlugin)
  → Check policy blocklist
  → Resolve dependencies (dependencyResolver)
  → Load from versioned cache path (getVersionedCachePath)
  → Extract hooks, commands, agents
  → Memoize result
```

**Cache System:**
```typescript
getVersionedCachePath(plugin): string
// Versioned cache prevents stale plugin code
// cleanupOrphanedPluginVersionsInBackground runs on startup
```

### 3.2 Plugin Manifest (`schemas.ts`)

```typescript
// plugin.json schema:
{
  name: string
  version: string
  description?: string
  hooks?: HookDefinition[]
  commands?: CommandDefinition[]
  agents?: AgentDefinition[]
  mcp?: McpServerConfig        // plugins can bundle MCP servers
  dependencies?: string[]
}
```

### 3.3 Validation (`validatePlugin.ts`)

```typescript
validatePlugin(manifest, path): ValidationResult
// Checks:
// - Required fields
// - Schema compliance
// - Hook format validity
// - Command type validity
// - Agent definition validity
```

### 3.4 Component Loading

| File | Component |
|------|-----------|
| `loadPluginHooks.ts` | Extract and register hook handlers |
| `loadPluginCommands.ts` | Extract slash commands |
| `loadPluginAgents.ts` | Extract agent definitions |
| `mcpPluginIntegration.ts` | MCP server from plugins |
| `mcpbHandler.ts` | MCP bundle handler |

### 3.5 Marketplace (`marketplaceManager.ts`)

```typescript
// Official marketplace discovery:
officialMarketplaceGcs.ts → GCS-hosted manifest
officialMarketplace*.ts   → Registry API integration

// Marketplace reconciliation:
reconciler.ts → Sync installed vs available
refresh.ts   → Background refresh
```

### 3.6 Plugin Management

| File | Purpose |
|------|---------|
| `installedPluginsManager.ts` | Track installed plugin versions |
| `pluginDirectories.ts` | Plugin seed directories |
| `cacheUtils.ts` | Cache management + orphan cleanup |
| `orphanedPluginFilter.ts` | Glob exclusions for plugin cache |

### 3.7 Enterprise Controls

| File | Purpose |
|------|---------|
| `pluginPolicy.ts` | Enterprise plugin policies |
| `pluginBlocklist.ts` | Blocked plugin list |
| `managedPlugins.ts` | Admin-managed plugin names |

---

## 4. Skill System Overview

### 4.1 Two Layers

```
src/skills/            — Skill loading & bundled skills
src/utils/skills/      — Skill hot-reload & file watching
```

### 4.2 Skill Lifecycle

```
Discovery → Loading → Parsing → Registration → Hot-Reload
    │          │         │           │              │
    ▼          ▼         ▼           ▼              ▼
Directories  Markdown  Frontmatter  commands.ts   chokidar
+ managed   files     + HooksSchema + skills       watcher
```

---

## 5. Skill Loading (`src/skills/`)

### 5.1 Main Loader (`loadSkillsDir.ts`)

**Scan Directories:**
```
1. ~/.claude/skills/          — user-level skills
2. .claude/skills/            — project-level skills
3. Plugin directories         — plugin-bundled skills
4. Managed skills             — enterprise-managed
5. Bundled skills             — built-in skills
6. MCP skills                 — MCP-sourced skills
```

**Loading Process:**
```typescript
loadAllSkills():
  → Scan all directories for .md files
  → Parse frontmatter (HooksSchema, effort, model, etc.)
  → Deduplicate by realpath
  → Integrate with command system
  → Export as Command[] for registration
```

**Key Functions:**
```typescript
getSkillsPath(): string[]           // all skill directories
clearSkillCaches(): void            // invalidate memo caches
onDynamicSkillsLoaded(): void       // signal for UI update
```

### 5.2 Bundled Skills (`bundled/*.ts`)

Built-in skill implementations:

| Skill | Purpose |
|-------|---------|
| `batch` | Batch operation skill |
| `debug` | Debug/troubleshooting skill |
| `api` | API-related skill |
| Various others | Domain-specific skills |

### 5.3 MCP Skills (`mcpSkillBuilders.ts`)

```typescript
// Builds skill objects from MCP server prompts
// Feature-gated by MCP_SKILLS
// Filtered in commands.ts getMcpSkillCommands()
```

---

## 6. Skill Hot-Reload (`src/utils/skills/skillChangeDetector.ts`)

### 6.1 File Watching

```typescript
skillChangeDetector:
  // Uses chokidar for file system watching
  // Bun: polling mode to avoid FSWatcher deadlock
  // Watches all skill directories
  
  // On change (debounced):
  1. clearSkillCaches()
  2. clearCommandsCache()
  3. executeConfigChangeHooks()
```

### 6.2 Debounce Strategy

Changes are debounced to prevent excessive cache invalidation during rapid edits (e.g., saving a SKILL.md file multiple times).

---

## 7. Skill-Command Integration

### 7.1 Skill Types as Commands

Skills register as commands with `type: 'prompt'`:

```typescript
// In commands.ts:
getSkillToolCommands():
  → filter skills by type === 'prompt'
  → filter by loadedFrom source
  
getSlashCommandToolSkills():
  → filter skills with hasUserSpecifiedDescription
  → available as /skill-name slash commands
```

### 7.2 SkillTool Integration

```typescript
// src/tools/SkillTool/
// Wraps skills as tools callable by the model
// Loads skill content + frontmatter hooks
// Executes in query context
```

---

## 8. Hook Integration

### 8.1 Plugin Hooks → Hook System

```
Plugin manifest hooks
    │
    ▼
loadPluginHooks.ts
    │
    ▼
hooksConfigManager.ts (merged with settings hooks)
    │
    ▼
bootstrap/state.registeredHooks
    │
    ▼
executePermissionRequestHooks / PreToolUse / PostToolUse / etc.
```

### 8.2 Skill Hooks

```typescript
// Skills with frontmatter hooks:
---
hooks:
  PreToolUse:
    - matcher: "BashTool"
      handler: "block"
---
// Registered via registerFrontmatterHooks
// Integrated into the same hook pipeline
```

---

## 9. Agent Integration

### 9.1 Plugin Agents

```
Plugin manifest agents
    │
    ▼
loadPluginAgents.ts
    │
    ▼
AgentDefinitionsResult (in ToolUseContext)
    │
    ▼
AgentTool uses agentDefinitions to resolve agent types
```

### 9.2 Built-in Agents (`src/tools/AgentTool/built-in/`)

Hardcoded agent definitions that are always available regardless of plugins.

---

## 10. Plugin-Skill Relationship

```
Plugins (full-featured extensions):
  ├── Can define hooks (pre/post tool, permission)
  ├── Can define commands (slash commands)
  ├── Can define agents (sub-agent types)
  ├── Can bundle MCP servers
  ├── Can bundle skills
  ├── Have marketplace distribution
  └── Have versioned caching

Skills (lightweight prompt extensions):
  ├── Markdown files with optional frontmatter
  ├── Register as prompt-type commands
  ├── Can define hooks via frontmatter
  ├── Hot-reloaded on file change
  ├── No marketplace (local only)
  └── No caching needed (read from disk)
```

---

## 11. Discovery & Loading Order

```
Startup:
  1. initBuiltinPlugins() → register built-in plugins
  2. initBundledSkills() → register built-in skills
  3. loadAllPluginsCacheOnly() → fast cache-based plugin load
  4. getCommands(cwd) → merge all command sources:
     └── skills + plugins + workflows + COMMANDS()
  5. skillChangeDetector → start file watching
  6. Background: cleanupOrphanedPluginVersionsInBackground
```

---

## 12. Enterprise Plugin Controls

```
Policy settings
    │
    ├── pluginPolicy.ts
    │   └── Enterprise plugin rules
    │
    ├── pluginBlocklist.ts
    │   └── Blocked plugin IDs
    │
    ├── managedPlugins.ts
    │   └── Admin-managed plugin list
    │
    └── settings.allowedMcpServers
        └── Whitelist for MCP servers from plugins
```
