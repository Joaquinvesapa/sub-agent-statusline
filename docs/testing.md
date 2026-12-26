# Testing

This repository uses **Vitest** (`vitest.config.ts`) and **@vitest/coverage-v8** to verify the OpenCode 2 plugin in `src/v2/`, shared text-width utilities, and the legacy OpenCode 1 `./runtime` export. There is no linter; TypeScript (`tsc --noEmit`) is the static check.

## Running checks

Install dependencies with lifecycle scripts disabled:

```sh
pnpm install --frozen-lockfile --ignore-scripts
```

Run the standard verification commands:

```sh
pnpm run typecheck
pnpm run test
pnpm run build
```

Additional scripts defined in `package.json`:

| Command | What it runs |
| --- | --- |
| `pnpm run test:watch` | `vitest` in watch mode. |
| `pnpm run test:coverage` | `vitest run --coverage` (V8 text + lcov report). |
| `pnpm run audit:prod` | `pnpm audit --prod --audit-level moderate`. |
| `pnpm run pack:dry-run` | `pnpm pack --dry-run` (runs `prepack` / `tsup` build and lists tarball files). |

Run a single test file while iterating:

```sh
pnpm exec vitest run src/v2/reconcile.test.ts
```

## Strategy overview

The suite has three parts:

1. **OpenCode 2 plugin tests (`src/v2/*.test.ts`)** — Deterministic unit tests for status derivation, row formatting, cursor selection, theme token resolution, `./server` packaging invariants, OpenTUI peer ranges, and mocked TUI keymap/slot registration.
2. **Shared helper tests (`src/text-width.test.ts`)** — Terminal column-width and truncation math used by both `src/v2/format.ts` and the legacy runtime.
3. **Legacy `./runtime` tests (`src/*.test.ts`, `test/index.integration.test.ts`)** — Unit and filesystem integration tests protecting the OpenCode 1 `./runtime` compatibility layer (`src/index.ts`).

Full terminal rendering inside a live OpenCode 2 / OpenTUI host is not automated in Vitest; visual changes to `src/v2/tui.tsx` are verified with a manual smoke test against a local build.

## Test file map

### OpenCode 2 plugin (`src/v2/`)

| File | What it covers |
| --- | --- |
| `src/v2/reconcile.test.ts` | `deriveStatus` precedence (live `running` over prior `outcome` for resumed children, `succeeded`/`failed`/`interrupted`, idle without outcome as `unknown`, 10-minute `stale` fallback), `isBusy`, `byPriority`, and `maxCandidates` capping. |
| `src/v2/format.test.ts` | `formatDuration`, `tokensFor`, `statusMarker`, `labelFor`, `elapsedFor` (ticking vs frozen vs resumed vs clock skew), `metaFor`, `modelLineFor` (catalog lookup, provider matching, fallbacks, width limits), and `wrapLabel`. |
| `src/v2/selection.test.ts` | `selectionIndex`, `moveSelection`, and `selectionTarget` across row reorders, removed rows, clamping, and empty lists. |
| `src/v2/theme.test.ts` | `resolveColor` for all `THEME_TOKENS` against RGBA values, string colors, missing paths, invalid values, and throwing theme getters. |
| `src/v2/server.test.ts` | `package.json` export resolution for `./server`, `.`, and `./tui`; static import check ensuring `server.ts` does not import `@opentui/*`, `solid-js`, or `tui`; and `serverPlugin` id + tolerant `setup()`. |
| `src/v2/tui.test.ts` | Mounts `SidebarSubagents` with mocked `@opencode/plugin/tui` and inert JSX to verify `<leader>z` (without colliding with `alt+b`/`alt+left`/`ctrl+left`), palette-only actions without focus, and focus-gated base-mode list keys (`j`, `k`, `enter`, `c`, `h`, `l`, `escape`). |
| `src/v2/peer-range.test.ts` | Checks `package.json` `peerDependencies` for `@opentui/core` and `@opentui/solid` accept shipped OpenCode 2 host versions and keep `<0.10.0` / `>=0.5.0` bounds. |

### Shared utilities

| File | What it covers |
| --- | --- |
| `src/text-width.test.ts` | `textColumns`, `takeColumns`, and `truncateToColumns` for ASCII, CJK/full-width text, combining marks, and ellipsis budgets. |

### Legacy `./runtime` (OpenCode 1) and harness

| File | What it covers |
| --- | --- |
| `src/events.test.ts` | V1 event parsing, session/subtask/tool extraction, correlation, and malformed payload safety. |
| `src/state.test.ts` | V1 `StatuslineState` transitions, semantic counters, rekeying, pruning, and `state.json` persistence/normalization. |
| `src/render.test.ts` | V1 text statusline rendering, duplicate collapse, visibility filtering, and `NO_COLOR`. |
| `src/reconcile.test.ts` | V1 status normalization and conservative stale-running reconciliation. |
| `src/subagent-classification.test.ts` | V1 work-item classification (`real-execution`, `execution-proxy`, `invocation-wrapper`). |
| `src/i18n.test.ts` | Locale detection and translation lookup used by the V1 runtime. |
| `test/index.integration.test.ts` | Integration tests for `src/index.ts`: initialization, `state.json` and `status.txt` writes, preserve-state mode, malformed events, and filesystem write failures. |
| `test/helpers/runtime-harness.ts` | Temp-dir creation, fixture loading, `state.json`/`status.txt` readers, `pathExists`, and `useFrozenTime`. |
| `test/setup.ts` | Global `afterEach` cleanup restoring real timers, mocks, selected runtime env vars, and registered temp directories. |
| `test/fixtures/events/*.json` | Canonical V1 event payloads (`malformed.json`, `session-created.json`, `tool-updated.json`). |

## Writing tests

Follow **Arrange / Act / Assert** and prefer semantic assertions over large snapshots.

### Adding a V2 unit test

Keep logic in pure modules (`reconcile.ts`, `format.ts`, `selection.ts`, `theme.ts`) and add cases to the co-located `src/v2/*.test.ts` file:

```ts
it("prefers live running over a prior outcome for a resumed child", () => {
  const row: V2Session = {
    id: "ses_child",
    parentID: "ses_parent",
    live: "running",
    outcome: "succeeded",
    time: { created: 0, updated: 100, idle: 100 },
  };

  expect(deriveStatus(row, 2_000_000)).toBe("running");
});
```

When testing registration or keymap wiring in `src/v2/tui.test.ts`, mock `@opencode/plugin/tui` and `@opentui/solid/jsx-dev-runtime` so the sidebar component can be invoked without mounting a terminal renderer.

### Adding a legacy `./runtime` test

Only touch `src/*.test.ts` or `test/index.integration.test.ts` when maintaining the legacy OpenCode 1 `./runtime` export. Use `createRuntimeHarness()` from `test/helpers/runtime-harness.ts` so each test writes to an isolated temp directory cleaned up by `test/setup.ts`.

## Coverage boundaries and manual smoke testing

`vitest.config.ts` collects V8 coverage over `src/**/*.ts` (excluding `src/**/*.test.ts`). Because `src/v2/tui.tsx` is a `.tsx` file, it is outside the `.ts` coverage glob; `src/v2/tui.test.ts` covers its keymap and slot wiring, while layout, theme rendering, and mouse behavior inside OpenCode 2 are checked manually:

1. Build the package (`pnpm run build`) and create a dev loader directory that re-exports `dist/tui.js` (OpenCode 2 resolves `<directory>/tui`):

   ```sh
   mkdir -p /tmp/subagent-monitor-dev
   echo 'export { default } from "/absolute/path/to/sub-agent-statusline/dist/tui.js";' \
     > /tmp/subagent-monitor-dev/tui.js
   ```

2. Point `~/.config/opencode/cli.json` `"plugins"` at `"/tmp/subagent-monitor-dev"` and restart OpenCode.
3. Run a subagent and verify sidebar rows, counters, elapsed ticks, model line, mouse click/hover, and keyboard controls (`<leader>z`, `j`/`k`, `Enter`, `c`, `h`/`l`, `Esc`).

## CI checks

`.github/workflows/ci.yml` runs on pull requests and pushes to `main` and `v1`:

1. `pnpm install --frozen-lockfile --ignore-scripts`
2. `pnpm typecheck`
3. `pnpm test`
4. `pnpm audit --prod --audit-level moderate`
5. `pnpm pack --dry-run`
6. Clean `npm install --dry-run` checks of the packed tarball against OpenCode 2 peer combinations (`latest`, `2.3`, `2.4`).

## Troubleshooting

- **Fake timers**: pass explicit `now` arguments to pure V2 helpers (`deriveStatus`, `elapsedFor`, `byPriority`) whenever possible; when fake timers are needed, use `useFrozenTime(...)` or `vi.useFakeTimers()` and let `test/setup.ts` restore real timers in `afterEach`.
- **Environment variables**: `test/setup.ts` restores `NO_COLOR`, `XDG_RUNTIME_DIR`, and `OPENCODE_SUBAGENT_STATUSLINE_*` variables after each test. Add any new mutated env var to `envKeys` there.
- **Experimental FFI warning**: running Vitest on recent Node versions may print an `ExperimentalWarning: FFI` notice when importing `@opentui/core` (for example in `src/v2/theme.test.ts`); this is expected and does not fail the suite.
