# Architecture

`opencode-subagent-statusline` 2.x is an OpenCode 2 TUI plugin built in `src/v2/`. Instead of parsing raw event logs or keeping its own shadow database of sessions, the plugin reads child sessions directly from the OpenCode 2 host (`context.data`), derives each child's status and display rows in pure modules, and mounts two Solid/OpenTUI UI slots.

```txt
OpenCode 2 host
  ├─ context.data.session.{family,get,list,status,sync}
  ├─ context.data.location.model.list
  ├─ context.data.listen (change signal)
  ├─ context.theme (ResolvedTheme)
  └─ context.storage.store ("prefs")
        ↓
src/v2/tui.tsx  ──▶  src/v2/reconcile.ts  (deriveStatus, byPriority, maxCandidates)
                ──▶  src/v2/format.ts     (labels, elapsed, tokens, model line, wrapLabel)
                        └─ src/text-width.ts (terminal column width)
                ──▶  src/v2/selection.ts  (ID-anchored keyboard cursor)
                ──▶  src/v2/theme.ts      (theme token resolution + fallbacks)
        ↓
  ├─ sidebar.content    → <SidebarSubagents /> + keymap layers
  └─ home.footer.status → <FooterSummary />
```

## Entrypoints

`package.json` publishes four export paths backed by three bundles built by `tsup.config.ts`:

| Entrypoint | Source | Built output | Role |
| --- | --- | --- | --- |
| `opencode-subagent-statusline` (`.`) | `src/v2/index.ts` | `dist/tui.js` + `dist/tui.d.ts` | Main OpenCode 2 TUI plugin. |
| `opencode-subagent-statusline/tui` | `src/v2/index.ts` | `dist/tui.js` + `dist/tui.d.ts` | Explicit alias for the OpenCode 2 TUI plugin. |
| `opencode-subagent-statusline/server` | `src/v2/server.ts` | `dist/server.js` + `dist/server.d.ts` | No-op server stub for OpenCode 2's server role. |
| `opencode-subagent-statusline/runtime` | `src/index.ts` | `dist/index.js` + `dist/index.d.ts` | Legacy OpenCode 1 file-based runtime (`state.json` / `status.txt`). |

OpenCode 2's host plugin loader expects a single default export from `Plugin.define(...)` and rejects extra named exports on plugin entrypoints. Both `src/v2/index.ts` and `src/v2/server.ts` enforce this by exporting only `default`.

## Module map (`src/v2/`)

| File | Responsibility |
| --- | --- |
| `src/v2/index.ts` | Package root (`.`) and `./tui` entrypoint; default-exports `src/v2/tui.tsx` without extra named exports. |
| `src/v2/plugin-id.ts` | Defines `PLUGIN_ID = "subagent-monitor"` in its own module so `server.ts` can share it without importing OpenTUI or Solid. |
| `src/v2/server.ts` | `./server` entrypoint; registers `PLUGIN_ID` via `@opencode/plugin` with an empty `setup()` so OpenCode 2's server process does not fall back to loading the TUI bundle. |
| `src/v2/tui.tsx` | OpenCode 2 TUI plugin: `setup(context)`, event coalescing (`200ms`), persisted prefs (`expanded`, `showCompleted`), `<SidebarSubagents>`, `<FooterSummary>`, mouse interaction, and keymap layers. |
| `src/v2/reconcile.ts` | Pure `V2Session` status derivation (`deriveStatus`, `isBusy`), priority sorting (`byPriority`), and completed-row capping (`maxCandidates`). |
| `src/v2/format.ts` | Pure row formatting: status markers, titles with agent suffix, elapsed duration, compact token counts, model/variant lookup, and column-aware wrapping. |
| `src/v2/selection.ts` | ID-anchored cursor tracking (`selectionIndex`, `moveSelection`, `selectionTarget`) so keyboard selection follows a subagent across list re-sorts. |
| `src/v2/theme.ts` | Semantic `@opencode/theme` token resolution (`THEME_TOKENS`, `resolveColor`) with duck-typed RGBA detection and hex fallbacks. |

Shared helper outside `src/v2/`:

- `src/text-width.ts` — Terminal display-column width utilities (`textColumns`, `takeColumns`, `truncateToColumns`) for ASCII, CJK/full-width characters, emoji, and combining marks. Used by `src/v2/format.ts` and the legacy runtime.

## How child session state is worked out

OpenCode 2 exposes session rows with `time.{created,updated,idle}` timestamps, an optional terminal `outcome` (`succeeded | failed | interrupted`), and live run status via `context.data.session.status?.(id)` (`"running" | "idle"`).

`src/v2/tui.tsx` maps each child session (entries with `parentID`) into a `V2Session` snapshot and passes it to `deriveStatus(session, now)` in `src/v2/reconcile.ts`. Status is resolved in strict precedence order:

1. **Missing session** → `unknown`.
2. **Host live status is `running`** (`session.live === "running"`) → `running`. Live status overrides any previous `outcome` (for example, a completed child session that was resumed) and ignores how long it has been quiet.
3. **Recorded `outcome`** → `done` when `outcome === "succeeded"`, or `error` when `outcome` is `"failed"` or `"interrupted"`.
4. **Finished without outcome** (`session.live === "idle"` or `session.time?.idle !== undefined`) → `unknown`. Treated as terminal, never `stale`.
5. **Time-based fallback** (only when the host does not expose live status and there is no `outcome` or `time.idle`): compares `now - (time.updated ?? time.created)` against `STALE_RUNNING_MS` (10 minutes). Strictly past 10 minutes → `stale`; otherwise → `running`.

| Derived status | Marker | Busy (`isBusy`) | Priority | Sidebar counter | Capped when history hidden |
| --- | --- | --- | --- | --- | --- |
| `running` | `[ ]` | Yes | 0 (first) | `run` | No |
| `stale` | `[~]` | No | 1 | `stale` (shown only if > 0) | No |
| `error` | `[x]` | No | 2 | `err` | No |
| `done` | `[✓]` | No | 3 | `done` | Yes (max 3 total with `unknown`) |
| `unknown` | `[-]` | No | 3 | Not counted | Yes (max 3 total with `done`) |

Sorting, capping, and elapsed time follow directly from `deriveStatus`:

- **Ordering (`byPriority`)**: active work first (`running` > `stale` > `error`), terminal rows last (`done` / `unknown`); ties break by most recent `time.updated` descending.
- **Capping (`maxCandidates`)**: when `prefs.showCompleted` is `false`, all `running`, `stale`, and `error` rows remain visible while terminal rows (`done` and `unknown`) are capped at `3` (`MAX_DONE_ROWS`).
- **Elapsed time (`elapsedFor`)**: ticks up to `now` (refreshed every `1000ms`) only while `deriveStatus` is `running`; for every other state it freezes at `time.idle ?? time.updated ?? now`.

## TUI lifecycle, slots, and interaction

`src/v2/tui.tsx` registers `PLUGIN_ID` (`"subagent-monitor"`) with `Plugin.define` from `@opencode/plugin/tui`:

- **Preferences**: stored via `context.storage.store<Prefs>("prefs", { initial: { expanded: true, showCompleted: false } })`.
- **Reactivity**: `context.data.listen` triggers a coalesced signal bump (`REFRESH_COALESCE_MS = 200`). Switching sessions triggers `context.data.session.sync(sessionID)` and resets the list cursor to the new parent session.
- **UI slots**:
  - `sidebar.content` mounts `<SidebarSubagents sessionID={input.sessionID} />`, showing children of the active session family (`context.data.session.family(sessionID)`), their counters, formatted labels (wrapped to 2 lines within `SIDEBAR_ROW_WIDTH = 34`), elapsed time, optional token totals (`tokens.input + tokens.output`), and optional model/variant lines resolved via `context.data.location.model.list(session.location)`.
  - `home.footer.status` mounts `<FooterSummary />`, scanning `context.data.session.list()` across all sessions and displaying `↳ <run> run · <done> done · <err> err` when any count is non-zero.
- **Mouse**: clicking the header toggles `expanded`; hovering highlights a row by session ID; a row navigates (`context.ui.router.navigate`) only when mouse down and mouse up occur on the same row.
- **Keymap layers**: registered inside `<SidebarSubagents>` (not `setup()`) because `context.keymap.layer` reads Solid component context:
  - Global layer (`mode: "global"`, priority `100`): `<leader>z` (`Toggle subagent list focus`) and two palette-only entries (`bind: false`): `Subagents: Toggle completed history` and `Subagents: Toggle monitor`.
  - Base-mode list layer (default mode, `enabled: focused`, priority `100`): `j`, `k`, `enter`, `c`, `h`, `l`, `escape`. Bare keys are inactive when unfocused or while any modal/dialog is open.
- **Theme colors**: `resolveColor` reads `context.theme` on each render so theme switches update immediately. RGBA objects are duck-typed (`buffer` typed array or array) rather than checked with `instanceof RGBA`, because the host can supply its own `@opentui/core` instance.
- **Cleanup**: `setup()` returns a teardown function that stops `data.listen`, releases both UI slots, and clears plugin-scoped references.

## Build and configuration

`tsup.config.ts` runs two ESM + `.d.ts` builds targeting `node22`:

1. `src/v2/index.ts` and `src/v2/server.ts` → `dist/tui.{js,d.ts}` and `dist/server.{js,d.ts}`, compiling JSX with `esbuild-plugin-solid` in Solid `universal` mode (`moduleName: "@opentui/solid"`) and marking host/runtime peers (`@opencode/plugin`, `@opencode/plugin/tui`, `@opencode/theme`, `@opentui/core`, `@opentui/solid`, `solid-js`) as external.
2. `src/index.ts` → `dist/index.{js,d.ts}` for the legacy `./runtime` export.

| File | Role |
| --- | --- |
| `package.json` | Package exports, scripts, Node `>=22.13`, `pnpm@11.2.2`, and OpenCode 2 / OpenTUI peer ranges. |
| `tsup.config.ts` | Dual bundle config for V2 (`tui`, `server`) and legacy `./runtime` (`index`). |
| `tsconfig.json` | Strict TypeScript config (`NodeNext`, `ES2022`, `jsxImportSource: "@opentui/solid"`). |
| `tsconfig.test.json` | TypeScript config extending `tsconfig.json` for test files. |
| `vitest.config.ts` | Vitest runner, `test/setup.ts`, and V8 coverage config. |
| `.github/workflows/ci.yml` | PR and `main` checks: frozen install (`--ignore-scripts`), typecheck, tests, prod audit, pack dry-run, and clean npm peer-resolution checks. |

## Tests as architecture contract

Pure V2 modules and host boundaries are covered by co-located Vitest suites under `src/v2/` (`reconcile.test.ts`, `format.test.ts`, `selection.test.ts`, `theme.test.ts`, `server.test.ts`, `tui.test.ts`, `peer-range.test.ts`) plus `src/text-width.test.ts`. Full visual rendering against a live OpenCode/OpenTUI terminal is verified manually rather than with E2E snapshots.

See [`docs/testing.md`](../testing.md) for the complete test map and commands.

## Legacy `./runtime` export (OpenCode 1)

`src/*.ts` (other than `src/text-width.ts`) and `opencode-subagent-statusline/runtime` (`dist/index.js`, built from `src/index.ts`) are the legacy OpenCode 1 file-based runtime. That path uses `@opencode-ai/plugin` (v1) to ingest V1 events (`src/events.ts`), maintain `StatuslineState` (`src/state.ts`, `src/reconcile.ts`, `src/subagent-classification.ts`), render text statuslines (`src/render.ts`, `src/i18n.ts`), and persist `state.json` and `status.txt`.

`./runtime` is kept only for OpenCode 1 compatibility and file-based diagnostics; the OpenCode 2 plugin in `src/v2/` does not import or execute it. The legacy OpenCode 1 TUI plugin itself lives on branch `v1` (`opencode-subagent-statusline@1.3.1` / `@legacy`).

## Next reading

- [Testing strategy](../testing.md)
- [TUI interface](./07-tui-interface.md)
- [Development and testing](./09-development-and-testing.md)
