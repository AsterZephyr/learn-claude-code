# Claude Code v2.1.88 - Architecture Overview

## Architecture Diagram

![Architecture Overview](diagrams/01-architecture-overview.svg)

## 1. Project Identity

- **Package**: `@anthropic-ai/claude-code`
- **Version**: 2.1.88
- **Runtime**: Node.js >= 18 (bundled with Bun)
- **UI Framework**: Custom Ink (React for terminal) + Yoga layout
- **Language**: TypeScript (bundled to single `cli.js` ~12MB + source map ~57MB)
- **License**: Proprietary (SEE LICENSE IN README.md)

## 2. High-Level Architecture

```
+-------------------------------------------------------------------+
|                         CLI Entry (cli.tsx)                        |
|  Fast paths: --version, --daemon-worker, bridge, session mgmt     |
+-------------------------------|-----------------------------------+
                                |
                                v
+-------------------------------------------------------------------+
|                       Main Loop (main.tsx)                         |
|  Config init -> Auth -> MCP -> Plugins -> Commands -> REPL launch |
+-------------------------------|-----------------------------------+
                                |
                    +-----------+-----------+
                    |                       |
                    v                       v
+-------------------+---+   +---+-----------------------+
|    UI Layer           |   |   Query Engine            |
|  Ink/React render     |   |  query.ts -> API call     |
|  Screens/Components   |   |  Token budget tracking    |
|  Keybindings          |   |  Auto-compaction          |
+-------------------+---+   |  Tool orchestration       |
                    |        +---+-----------+-----------+
                    |            |           |
                    v            v           v
+-------------------+---+ +-----+-----+ +---+-----------+
|  State Management     | | Tool Sys  | | Services      |
|  AppStateStore        | | 40+ tools | | API client    |
|  bootstrap/state.ts   | | Registry  | | MCP           |
|  Store<T> pattern     | | Perms     | | Analytics     |
+-----------------------+ +-----------+ | Compaction    |
                                        | LSP/OAuth     |
                                        +---------------+
```

## 3. Module Map

### Core (Application Backbone)

| Directory | Files | Responsibility |
|-----------|-------|----------------|
| `entrypoints/` | cli.tsx, sdk/ | Bootstrap, fast-path dispatch |
| `main.tsx` | ~800 lines | Full initialization, REPL launch |
| `bootstrap/` | state.ts | Global mutable state (session, auth, telemetry) |
| `state/` | store.ts, AppStateStore.ts | Immutable state management |
| `query/` | query.ts, config, deps, tokenBudget | Query execution engine |
| `context/` | mailbox, notifications, stats, voice | React context providers |

### Tool & Command System

| Directory | Files | Responsibility |
|-----------|-------|----------------|
| `Tool.ts` | Single file | Tool interface & types |
| `tools.ts` | Single file | Central tool registry |
| `tools/` | 40+ subdirs | Individual tool implementations |
| `commands.ts` | Single file | Command registry |
| `commands/` | 90+ subdirs | Slash command implementations |

### UI Layer

| Directory | Files | Responsibility |
|-----------|-------|----------------|
| `ink/` | reconciler, renderer, events, layout | Custom terminal rendering engine |
| `components/` | 30+ subdirs | UI components (messages, permissions, diffs...) |
| `screens/` | REPL.tsx, etc. | Top-level screen containers |
| `keybindings/` | binding system | Keyboard shortcut management |
| `vim/` | vim mode | Vim keybinding emulation |

### Extension Systems

| Directory | Files | Responsibility |
|-----------|-------|----------------|
| `hooks/` | lifecycle, permissions | Hook execution engine |
| `plugins/` | loader, bundled/ | Plugin architecture |
| `skills/` | loader, bundled/ | Skill system (prompt commands) |
| `services/mcp/` | client, config | Model Context Protocol integration |

### Infrastructure

| Directory | Files | Responsibility |
|-----------|-------|----------------|
| `bridge/` | 31 files | CCR (Claude Code Remote) bridge |
| `remote/` | remote execution | Remote session management |
| `tasks/` | 5 task types | Background task execution |
| `coordinator/` | coordinator mode | Multi-worker orchestration |
| `server/` | HTTP server | Local API server |

### Data & Config

| Directory | Files | Responsibility |
|-----------|-------|----------------|
| `schemas/` | hooks.ts, settings | Configuration schemas (Zod) |
| `constants/` | 21 files | API limits, prompts, messages |
| `memdir/` | 8 files | Memory system (MEMORY.md) |
| `migrations/` | 11 files | Settings schema migrations |
| `outputStyles/` | style loader | Output formatting styles |

### Support

| Directory | Files | Responsibility |
|-----------|-------|----------------|
| `services/` | 20+ subdirs | API, analytics, compact, LSP, OAuth... |
| `utils/` | 30+ subdirs | Git, bash, file, model, permissions... |
| `native-ts/` | yoga, color-diff, file-index | Pure TS native module ports |
| `types/` | message, hooks, plugin, ids | Shared type definitions |
| `buddy/` | companion system | Easter egg companion pet |
| `voice/` | voice input | Voice input handling |

## 4. Dependency Graph (Simplified)

```
cli.tsx
  |
  +---> main.tsx
  |       |
  |       +---> commands.ts (registry) ---> commands/*
  |       |
  |       +---> tools.ts (registry) -----> tools/*
  |       |
  |       +---> REPL.tsx (screen)
  |               |
  |               +---> query.ts
  |               |       |
  |               |       +---> services/api/ (Claude API)
  |               |       +---> services/tools/ (tool orchestration)
  |               |       +---> services/compact/ (message compaction)
  |               |       +---> query/tokenBudget.ts
  |               |       +---> query/stopHooks.ts
  |               |
  |               +---> AppStateStore.ts
  |               |       |
  |               |       +---> store.ts (generic Store<T>)
  |               |       +---> bootstrap/state.ts (global state)
  |               |
  |               +---> hooks/ (lifecycle hooks)
  |               +---> services/mcp/ (MCP connections)
  |               +---> services/plugins/ (plugin management)
  |
  +---> bridge/bridgeMain.ts (CCR mode)
  +---> tasks/* (background tasks)
  +---> coordinator/ (multi-worker)
```

## 5. Circular Dependency Resolution

Claude Code uses several patterns to break import cycles:

1. **Bootstrap State Isolation**: `bootstrap/state.ts` is a leaf module with no imports from `src/`, providing global state via getters/setters
2. **Lazy Requires**: Conditional `require()` to defer module evaluation (e.g., TeamCreateTool <-> tools.ts)
3. **Schema Extraction**: `schemas/hooks.ts` extracted from settings to break settings <-> plugins cycle
4. **Feature Flag Dead Code**: `feature('FLAG')` from Bun bundler enables tree-shaking entire branches

## 6. Feature Gating System

```
+------------------+     +-------------------+     +------------------+
| Compile-time     |     | Runtime (cached)  |     | Environment      |
| feature('FLAG')  |     | checkGate_CACHED  |     | process.env.*    |
| Bun tree-shaking |     | GrowthBook flags  |     | CLAUDE_CODE_*    |
+------------------+     +-------------------+     +------------------+
```

Key gates:
- `feature('KAIROS')` - Assistant mode (internal)
- `feature('BRIDGE_MODE')` - CCR bridge support
- `checkGate('tengu_ccr_bridge_multi_session')` - Multi-session bridge
- `CLAUDE_CODE_REMOTE` env - Remote execution mode
- `USER_TYPE` (ant vs external) - Internal vs public features

## 7. Data Flow: User Input to Response

```
User types prompt
        |
        v
  PromptInput component
        |
        v
  processUserInput()
        |
        +---> Slash command? ---> commands.ts dispatch
        |
        +---> Regular prompt
                |
                v
          query.ts entry
                |
                +---> Pre-query hooks
                |
                +---> Message normalization
                |
                +---> Token budget check
                |       |
                |       +---> Auto-compact if needed
                |
                +---> API call (services/api/claude.js)
                |       |
                |       +---> Streaming response
                |
                +---> Tool use detected?
                |       |
                |       +---> Permission check (hooks/toolPermission/)
                |       +---> Tool execution (tools/*)
                |       +---> Result back to model
                |       +---> Loop (next API call)
                |
                +---> Text response
                |
                +---> Post-sampling hooks
                |
                +---> Stop hooks
                |
                v
          Render in UI
```

## 8. Cross-Reference Index

| Topic | Document |
|-------|----------|
| Startup & initialization | [01-bootstrap.md](01-bootstrap.md) |
| Store pattern & state | [02-state-management.md](02-state-management.md) |
| Query execution loop | [03-query-engine.md](03-query-engine.md) |
| Tool definitions & registry | [04-tool-system.md](04-tool-system.md) |
| Slash commands | [05-command-system.md](05-command-system.md) |
| Terminal rendering | [06-ui-rendering.md](06-ui-rendering.md) |
| Hook lifecycle | [07-hooks-system.md](07-hooks-system.md) |
| Plugins & skills | [08-plugin-skills.md](08-plugin-skills.md) |
| MCP protocol | [09-mcp-integration.md](09-mcp-integration.md) |
| Remote bridge (CCR) | [10-bridge-remote.md](10-bridge-remote.md) |
| Tasks & coordination | [11-task-coordinator.md](11-task-coordinator.md) |
| Memory & persistence | [12-memory-persistence.md](12-memory-persistence.md) |
| Service layer | [13-services.md](13-services.md) |
| Security & permissions | [14-security-permissions.md](14-security-permissions.md) |
| Utility modules | [15-utilities.md](15-utilities.md) |
