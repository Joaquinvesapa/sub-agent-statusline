# Development and testing

This guide explains how to set up the project locally, which commands to run, and how to think about tests for `opencode-subagent-statusline`.

Practical rule:

> The deterministic core is tested with Vitest. The full UI inside the OpenCode/OpenTUI host is validated with manual smoke tests when visual behavior changes.

## Requirements

According to `package.json` and `.github/workflows/ci.yml`, the project expects:

- Node.js 22.13+ (`engines.node: ">=22.13"`)
- pnpm 11.2.2 (`packageManager: "pnpm@11.2.2"`)

Use the pnpm version declared in `package.json` and respect the lockfile.

## Local install

```sh
pnpm install --ignore-scripts
```

## Main commands

| Command | Purpose |
| --- | --- |
| `pnpm build` | Build the package with `tsup`. |
| `pnpm dev` | Run `tsup --watch`. |
| `pnpm typecheck` | Run TypeScript checks without emitting files. |
| `pnpm test` | Run the Vitest suite once. |
| `pnpm test:watch` | Run Vitest in watch mode. |
| `pnpm test:coverage` | Generate V8 coverage. |
| `pnpm pack --dry-run` | Simulate the npm package contents. |

Recommended pre-PR checklist:

```sh
pnpm typecheck
pnpm test
pnpm build
```

If packaging or published files changed:

```sh
pnpm pack --dry-run
```

## Build outputs

`tsup.config.ts` creates the built outputs from `src/v2/` (OpenCode 2) and `src/index.ts` (experimental runtime):

| Source | Output | Use |
| --- | --- | --- |
| `src/v2/index.ts` (`src/v2/tui.tsx`) | `dist/tui.js` + types | Main OpenCode 2 TUI plugin. |
| `src/v2/server.ts` | `dist/server.js` + types | OpenCode 2 server stub. |
| `src/index.ts` | `dist/index.js` + types | Runtime file-based plugin. |

Package entrypoints:

```txt
opencode-subagent-statusline
opencode-subagent-statusline/tui
opencode-subagent-statusline/server
opencode-subagent-statusline/runtime
```

## TypeScript files

| File | Role |
| --- | --- |
| `tsconfig.json` | Base source config. NodeNext, ES2022, strict, JSX for `@opentui/solid`. |
| `tsconfig.test.json` | Test config for Vitest and setup files. |
| `tsup.config.ts` | Runtime and TUI build config. |

## Test strategy

The project uses Vitest with two main layers:

1. **Unit tests** for deterministic logic.
2. **Runtime integration tests** for filesystem and OpenCode-style event handling.

Deep visual TUI E2E automation is intentionally deferred to avoid brittle host-driven tests.

## Test map

| File | Validates |
| --- | --- |
| `src/events.test.ts` | Event parsing, ID extraction, correlation, malformed payload safety. |
| `src/i18n.test.ts` | Locale detection and translation lookup for the legacy runtime. |
| `src/state.test.ts` | State, counters, transitions, pruning, persistence, normalization. |
| `src/render.test.ts` | Text rendering, collapse, visibility, duration, tokens, color/no-color. |
| `src/reconcile.test.ts` | Status normalization, stale-running, backoff, fail-closed behavior. |
| `src/subagent-classification.test.ts` | Legacy work-item classification (`real-execution`, `execution-proxy`, `invocation-wrapper`). |
| `src/text-width.test.ts` | Terminal column width for CJK/full-width text, combining marks, and truncation. |
| `src/v2/tui.test.ts` | OpenCode 2 TUI plugin registration, keymaps, slots, and preferences. |
| `src/v2/reconcile.test.ts` | OpenCode 2 status reconciliation and resumed subagent transitions. |
| `src/v2/format.test.ts` | OpenCode 2 formatting, durations, and labels. |
| `src/v2/selection.test.ts` | OpenCode 2 ID-anchored keyboard cursor selection across list re-sorts. |
| `src/v2/theme.test.ts` | OpenCode 2 semantic theme token resolution and hex fallbacks. |
| `src/v2/server.test.ts` | OpenCode 2 `./server` export resolution, dependency isolation, and no-op `setup()`. |
| `src/v2/peer-range.test.ts` | OpenCode 2 peer dependency range compatibility. |
| `test/index.integration.test.ts` | Runtime plugin, `state.json`, `status.txt`, preserve-state, filesystem failures. |
| `test/helpers/runtime-harness.ts` | Helpers for temp dirs, fixtures, env vars, and fake time. |
| `test/setup.ts` | Global cleanup for timers, mocks, env vars, and temp dirs. |

## Coverage

Configured in `vitest.config.ts`:

```ts
coverage: {
  provider: "v8",
  reporter: ["text", "lcov"],
  include: ["src/**/*.ts"],
  exclude: ["src/**/*.test.ts", "src/tui.tsx"],
}
```

Important:

> `src/v2/tui.tsx` is outside coverage because `include: ["src/**/*.ts"]` only matches `.ts` files (`src/tui.tsx` in `exclude` is a leftover V1 path). Do not claim the complete visual TUI is automatically covered.

Coverage focuses on deterministic `.ts` modules: events, state, render, reconcile, text width helpers, v2 helpers, and runtime.

## Arrange / Act / Assert

Tests should follow this structure:

```ts
it("persists a supported event", async () => {
  // Arrange
  const harness = await createRuntimeHarness();
  const plugin = await SubagentStatusline({} as Parameters<typeof SubagentStatusline>[0]);
  const event = await readJsonFixture("session-created");

  // Act
  await plugin.event?.({ event } as never);

  // Assert
  const state = await readRuntimeState(harness.statePath);
  expect(state.children.ses_child_1.status).toBe("running");
});
```

Prefer semantic assertions over large snapshots.

Good:

```ts
expect(output).toContain("1 running");
expect(output).toContain("Review auth changes");
```

More brittle:

```ts
expect(output).toMatchSnapshot();
```

## Adding a unit test

1. Identify the behavior to protect.
2. Pick the colocated test file:
   - `src/v2/reconcile.test.ts`, `src/v2/format.test.ts`, `src/v2/selection.test.ts`, `src/v2/tui.test.ts`
   - `src/events.test.ts`
   - `src/state.test.ts`
   - `src/render.test.ts`
   - `src/reconcile.test.ts`
3. Build minimal inputs.
4. Call the public function or helper under test.
5. Assert visible behavior, not accidental implementation detail.

Conceptual example:

```ts
it("does not count tool wrappers", () => {
  const state = createEmptyState();

  upsertRunningChild(state, {
    id: "tool:prt_1",
    source: "tool",
  });

  expect(state.totalExecuted).toBe(0);
});
```

## Adding a runtime integration test

Integration tests live in `test/**/*.integration.test.ts`.

Use the harness to isolate filesystem and env vars:

```ts
it("writes runtime output after an event", async () => {
  const harness = await createRuntimeHarness();
  const plugin = await SubagentStatusline({} as Parameters<typeof SubagentStatusline>[0]);
  const event = await readJsonFixture("session-created");

  await plugin.event?.({ event } as never);

  expect(await readStatusText(harness.textPath)).toContain("Review auth changes");
});
```

Useful helpers:

| Helper | Use |
| --- | --- |
| `createRuntimeHarness()` | Creates temp dir and isolated state. |
| `readJsonFixture(name)` | Reads `test/fixtures/events/<name>.json`. |
| `readRuntimeState(path)` | Reads `state.json`. |
| `readStatusText(path)` | Reads `status.txt`. |
| `pathExists(path)` | Checks existence without throwing. |
| `useFrozenTime(iso)` | Freezes time with fake timers. |

## Fixtures

Fixtures live in:

```txt
test/fixtures/events/
```

Keep them small and representative. Avoid huge dumps unless payload size is part of the behavior under test.

## Fake timers

For time-dependent tests:

- freeze time explicitly in Arrange;
- avoid shared global state;
- let `test/setup.ts` restore real timers after the test.

```ts
useFrozenTime("2026-01-01T00:00:00.000Z");
```

## Test environment variables

`test/setup.ts` restores plugin env vars after each test.

If a new env var is mutated by tests, add it to the cleanup list in `test/setup.ts`.

## What not to test yet

Do not add deep automation yet for:

- full OpenTUI visual snapshots;
- complete host-driven OpenCode navigation;
- broad E2E over `src/v2/tui.tsx`.

For real UI changes, prefer:

1. unit tests for extractable logic;
2. command/keymap tests if registration or keybindings changed;
3. manual OpenCode smoke test.

## Manual TUI smoke test

When changing `src/v2/tui.tsx`, `src/v2/format.ts`, or visible behavior on OpenCode 2:

1. Build and create a local dev directory that re-exports `dist/tui.js` (OpenCode 2 resolves `<directory>/tui`):

   ```sh
   pnpm build
   mkdir -p /tmp/subagent-monitor-dev
   echo 'export { default } from "/absolute/path/to/sub-agent-statusline/dist/tui.js";' \
     > /tmp/subagent-monitor-dev/tui.js
   ```

2. Configure OpenCode 2 in `~/.config/opencode/cli.json`:

   ```json
   {
     "$schema": "https://opencode.ai/v2/cli.json",
     "plugins": ["/tmp/subagent-monitor-dev"]
   }
   ```

3. Restart OpenCode.
4. Run a delegation/subagent.
5. Verify sidebar, statuses, and duration.
6. Test `<leader>z`, `j`/`k`, `h`/`l`, `c`, `Enter`, and `Esc`.
7. If token/context data exists, confirm it does not break the row.
8. Check logs if the plugin does not load.

## CI

PR workflow: `.github/workflows/ci.yml`.

It runs:

```sh
pnpm install --frozen-lockfile --ignore-scripts
pnpm typecheck
pnpm test
```

Plus production dependency audit, `pnpm pack --dry-run`, and clean tarball install smoke checks against OpenCode 2 peer ranges.

If your change touches build, package exports, published assets, or `package.json.files`, run `pnpm build` and `pnpm pack --dry-run` locally as well.

## Contribution practices

From `CONTRIBUTING.md`:

- prefer issue-first for non-trivial changes;
- keep PRs small and reviewable;
- use Conventional Commits;
- never commit secrets;
- explain what changed, why, and how it was validated.

Example commits:

```txt
feat: add runtime summary grouping
fix: handle missing token metadata
docs: clarify local setup
```

## Quick checklist by change type

| Change | Minimum recommended validation |
| --- | --- |
| Docs only | Check links and Markdown formatting. |
| Events/state/render | `pnpm test`, focused tests. |
| TypeScript/API | `pnpm typecheck`, `pnpm test`. |
| Visual TUI | `pnpm build`, manual OpenCode smoke test. |
| Packaging | `pnpm build`, `pnpm pack --dry-run`. |
| CI/release | Review workflows and document impact. |
