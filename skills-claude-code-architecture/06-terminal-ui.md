# Claude Code Architecture — 06 Terminal UI

## Trigger

Use this skill when you need to understand Claude Code's terminal rendering engine (custom Ink), React-based terminal components, screen architecture, the design system, prompt input, and message rendering.

---

## 1. Custom Ink Engine (`src/ink/`)

### 1.1 Architecture Overview

Claude Code uses a **vendored/custom fork** of Ink — NOT the npm `ink` package. It implements:

```
react-reconciler (custom host config)
  └── Custom DOM (dom.ts)
       └── Yoga Layout (layout/)
            └── Frame/Double-Buffer (frame.ts, screen.ts)
                 └── ANSI Output (log-update.ts, terminal.ts)
                      └── Terminal Escape Sequences (termio/*)
```

### 1.2 Key Files

| File | Purpose |
|------|---------|
| `reconciler.ts` | `createReconciler` — host components `box`/`text`, connects `Dispatcher`, focus, styles |
| `ink.tsx` | `Ink` class — stdin raw mode, throttled render, `LogUpdate` diff-write, selection/search highlight, `ConcurrentRoot` |
| `renderer.ts` | Yoga width/height → `createScreen`, alt-screen height clamping to `terminalRows` |
| `render-node-to-output.ts` | Yoga nodes → grid cells |
| `output.ts` | Output buffer management |
| `screen.ts` | Grid cells, style pools, hyperlink pools |
| `frame.ts` | Frame diffing and double-buffer |
| `dom.ts` | Custom DOM node implementation |
| `root.ts` | `renderSync`/`createRoot` API, `getInstance` stdout reuse, `wrappedRender` microtask boundary |

### 1.3 Reconciler (`reconciler.ts`)

Custom `react-reconciler` host config supporting:
- Host components: `box`, `text`
- `Dispatcher` integration for event handling
- Focus management
- Style application via `applyStyles`

### 1.4 Ink Class (`ink.tsx`)

```typescript
class Ink {
  // stdin raw mode management
  // Throttled rendering (prevents excessive redraws)
  // LogUpdate: diff-based screen writing
  // Selection/search highlighting
  // ConcurrentRoot for React 18 features
  // Performance/profiling hooks
}
```

### 1.5 Root API (`root.ts`)

```typescript
renderSync(element): Root           // synchronous render
createRoot(element): Root           // async root creation
getInstance(stdout): Instance       // reuse per stdout
wrappedRender(element): void       // microtask boundary (prevents first-frame + scrollback glitch)
patchConsole(): void               // intercepts console.log for clean output
```

**Instance Map:** Multiple instances managed per stdout for cleanup coordination.

### 1.6 Terminal IO (`termio/`)

Low-level ANSI/CSI/SGR/OSC escape sequences:

| File | Coverage |
|------|---------|
| `ansi.ts` | ANSI escape helpers |
| `csi.ts` | CSI sequences (cursor, erase, scroll) |
| `sgr.ts` | SGR (color, style) sequences |
| `dec.ts` | DEC private modes (cursor visibility, alt screen) |
| `osc.ts` | OSC sequences (clipboard, tab status, hyperlinks) |

Extensive handling for terminal-specific quirks: iTerm, Kitty, alt-screen boundaries, etc.

### 1.7 Events (`events/`)

| File | Purpose |
|------|---------|
| `keyboard.ts` | Keyboard input parsing |
| `click.ts` | Mouse click handling |
| `focus.ts` | Focus management |
| `emitter.ts` | Event emitter |
| `dispatcher.ts` | Event dispatch to React tree |

### 1.8 Hooks (`hooks/`)

| Hook | Purpose |
|------|---------|
| `use-input` | Keyboard input handling |
| `use-terminal-focus` | Focus tracking |
| `use-selection` | Text selection |
| `use-viewport` | Viewport dimensions |
| `use-title` | Terminal title |
| `use-tab-status` | Tab status bar |

### 1.9 Built-in Components (`components/`)

| Component | Purpose |
|-----------|---------|
| `Box` | Flex container (maps to Yoga node) |
| `Text` | Text rendering with styles |
| `App` | App wrapper |
| `Link` | Clickable hyperlinks |
| `ScrollBox` | Scrollable container |
| `AlternateScreen` | Alt-screen management |
| `Button` | Interactive button |

---

## 2. Design System (`src/components/design-system/`)

### 2.1 Presentation Primitives

| Component | Purpose |
|-----------|---------|
| `Pane` | Content panel with optional title/border |
| `Dialog` | Modal dialog |
| `Tabs` | Tab navigation |
| `ListItem` | List item with selection |
| `ThemedBox` / `ThemedText` | Theme-aware containers/text |
| `ThemeProvider` | Theme configuration (auto follows system/OSC 11) |
| `FuzzyPicker` | Fuzzy search picker |
| `ProgressBar` | Progress indicator |
| `KeyboardShortcutHint` | Shortcut display |
| `StatusIcon` | Status indicators |
| `Divider` | Visual separator |
| `Ratchet` | Ratchet animation |
| `LoadingState` | Loading placeholder |
| `Byline` | Attribution text |
| `color.ts` | Color utilities |

### 2.2 Theme System

```typescript
// ThemeProvider uses useStdin's internal querier for terminal capability detection
// Supports: auto (system theme / OSC 11), light, dark, custom
// Integrates with src/utils/theme.js config names
```

---

## 3. Screens (`src/screens/`)

Screens are **top-level route components** — commands with `local-jsx` type are thin wrappers.

### 3.1 REPL Screen (`REPL.tsx`)

The main session UI — largest component:

```
REPL.tsx
  ├── Message list (scrollable)
  ├── Slash command handling
  ├── PromptInput component
  ├── Permission/Elicitation dialogs
  ├── Remote/SSH/IDE integration
  ├── Cost display
  ├── Keyboard shortcuts
  ├── Swarm/teammate panel
  ├── Plugin startup checks
  └── Full AppState consumption
```

### 3.2 Doctor Screen (`Doctor.tsx`)

Diagnostic UI:
```
Doctor.tsx
  ├── getDoctorDiagnostic()
  ├── checkContextWarnings()
  ├── Dist tag version checks
  ├── Agent/MCP/plugin error aggregation
  ├── Pane layout
  └── PressEnterToContinue
```

### 3.3 ResumeConversation Screen (`ResumeConversation.tsx`)

Session restoration:
```
ResumeConversation.tsx
  ├── Progressive log loading
  ├── loadConversationForResume()
  ├── REPL re-mount
  ├── Worktree/PR filtering
  ├── Fork handling
  └── Billing props
```

---

## 4. PromptInput (`src/components/PromptInput/`)

### 4.1 Architecture

Multi-mode input component — the bottom bar of the REPL:

```
PromptInput.tsx (main, heavy hooks)
  ├── inputModes.ts (mode state machine)
  ├── ShimmeredInput (styled text input)
  ├── HistorySearchInput (Ctrl+R)
  ├── PromptInputFooter* (status bar variants)
  ├── PromptInputQueuedCommands.tsx (command queue)
  ├── Notifications (pending notifications)
  ├── VoiceIndicator (voice input)
  └── SandboxPromptFooterHint (sandbox status)
```

### 4.2 Input Modes

- Normal text input
- Vim mode (full modal editing)
- History search (Ctrl+R reverse search)
- Queued command preview
- Paste mode (image/file paste)
- @-reference mode (file/dir references)
- Slash command mode (`/` prefix)
- Permission mode toggle

### 4.3 Integration

Tightly coupled with:
- `AppState` (model, permissions, fast mode, effort, advisor)
- `useKeybinding` (keyboard shortcut layer)
- Command queue system
- Voice input system
- Buddy/companion display

---

## 5. Message Components (`src/components/messages/`)

### 5.1 Message Type Renderers

Organized by message source:

**User Messages:**
- `UserPromptMessage` — initial prompt
- `UserTextMessage` — text content
- Various `User*Message` variants

**Assistant Messages:**
- `AssistantTextMessage` — text response
- `AssistantThinkingMessage` — thinking display
- `AssistantToolUseMessage` — tool call display
- `GroupedToolUseContent` — grouped tool calls

**Tool Results:**
- `UserToolResultMessage/Success` — successful result
- `UserToolResultMessage/Error` — error result
- `UserToolResultMessage/Canceled` — canceled tool
- `UserToolResultMessage/Reject` — permission rejected

**System Messages:**
- `CompactBoundaryMessage` — compaction boundary
- `PlanApprovalMessage` — plan mode approval
- `RateLimitMessage` — rate limit notification
- `TaskAssignmentMessage` — task delegation
- `HookProgressMessage` — hook execution progress

### 5.2 Alignment

Each component maps to a type in `src/types/message.ts` and the tool result rendering pipeline.

---

## 6. Screen Routing Pattern

```
commands/doctor/index.ts (type: 'local-jsx')
  └── load: () => import('./doctor.js')
       └── doctor.tsx: renders <Doctor />
            └── src/screens/Doctor.tsx (actual UI)

commands/compact/index.ts (type: 'local')
  └── load: () => import('./compact.js')
       └── compact.ts: pure function, returns data
```

**Commands** are the routing layer; **Screens** are the UI layer; **Design System** provides shared primitives.

---

## 7. Rendering Pipeline

```
React Component Tree
    │
    ▼
react-reconciler (src/ink/reconciler.ts)
    │
    ▼
Custom DOM Nodes (src/ink/dom.ts)
    │
    ▼
Yoga Layout (src/ink/layout/)
    │
    ▼
Grid Cells + Style Pools (src/ink/screen.ts)
    │
    ▼
Frame Diff (src/ink/frame.ts)
    │
    ▼
ANSI Escape Sequences (src/ink/termio/*)
    │
    ▼
stdout (LogUpdate diff-write)
```
