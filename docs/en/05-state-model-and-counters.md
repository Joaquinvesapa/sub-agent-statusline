# State model and counters

In OpenCode 2, the host owns session records, so the plugin keeps no shadow `StatuslineState`, writes no `state.json` or `status.txt`, and tracks no cumulative `totalExecuted` counter. Instead, `src/v2/` splits state into three small layers:

1. **Read-only session snapshots (`V2Session`)** projected from `context.data` on each refresh.
2. **Two persisted UI preferences (`Prefs`)** stored through `context.storage.store("prefs", ...)`.
3. **Ephemeral TUI signals** for focus, keyboard selection, pointer state, and clocks.

```txt
context.data (host) ──▶ V2Session snapshot (read-only)
                          ↓
                    deriveStatus(session, now)   [src/v2/reconcile.ts]
                          ↓
              ┌───────────┴───────────┐
              ▼                       ▼
      Sidebar counters         Footer counters
    (active family, uncapped:  (all sessions:
     run, done, err, stale)     run via isBusy, done, err)
```

## `V2Session` snapshot

`src/v2/tui.tsx` maps host session objects into the structural `V2Session` type defined in `src/v2/reconcile.ts`:

```ts
interface V2Session {
  id: string;
  parentID?: string;
  title?: string;
  agent?: string;
  model?: { id: string; providerID: string; variant?: string };
  location?: { directory: string };
  outcome?: "succeeded" | "failed" | "interrupted";
  live?: "idle" | "running";
  tokens?: { input?: number; output?: number; total?: number };
  time?: { created?: number; updated?: number; idle?: number };
}
```

Key details for contributors:

- **Child identification**: only sessions with a truthy `parentID` enter the monitor. Every visible row corresponds to a real OpenCode 2 session ID (`id`).
- **Live status**: `live` is populated separately from `context.data.session.status?.(id)` because `Session.Info` timestamps and `outcome` alone cannot tell whether a child is currently executing.
- **Tokens**: `resolveTokensTotal` in `src/v2/format.ts` sums `tokens.input + tokens.output` when either field is a number (it does not use `tokens.total`).
- **Timestamps**: `time.{created,updated,idle}` are raw epoch milliseconds.

## Status derivation invariants (`deriveStatus`)

The full 5-step precedence order and marker table live in [Architecture](./03-architecture.md#how-child-session-state-is-worked-out). Four subtle rules in `src/v2/reconcile.ts` explain why `deriveStatus(session, now)` is written that way:

- **Resumed children stay `running`**: a completed child session that is resumed keeps its previous `outcome` and `time.idle` while executing again. Checking `session.live === "running"` first ensures resumed children report `"running"`, count as busy, and keep their elapsed timer moving.
- **Idle without `outcome` is `unknown`, never `stale`**: legacy rows or interrupted processes may report `live === "idle"` or carry `time.idle` without an `outcome`. Treating them as terminal `"unknown"` prevents reopened old sessions from showing false `stale` or `running` children.
- **Time-based fallback is last**: `STALE_RUNNING_MS` (`10 * 60_000`, 10 minutes) applies only when `live` is `undefined` and neither `outcome` nor `time.idle` is set. It compares `now - (time.updated ?? time.created) > STALE_RUNNING_MS`, so a session exactly at the 10-minute boundary stays `"running"`.
- **`isBusy` excludes `stale`**: `isBusy(session, now)` returns `true` only for `"running"`. Because `"stale"` is an activity-based guess, excluding it keeps stale rows from inflating the footer `run` count.

## Live counters: sidebar vs home footer

Counters are derived directly from current host snapshots on each refresh; nothing is persisted or accumulated across deleted sessions.

| Surface | Scope | Counted statuses | Omitted / hidden rules |
| --- | --- | --- | --- |
| `<SidebarSubagents>` | `childrenOf(props.sessionID)` (all children of the active parent, **before** row capping) | `running` (`● <n> run`), `done` (`✓ <n> done`), `error` (`✕ <n> err`), `stale` (`◐ <n> stale`) | `stale` line renders only when `stale > 0`; `unknown` is not counted. Header and main counter line always render, even at `0`. |
| `<FooterSummary>` | `allSubagents()` (all child sessions across OpenCode) | `running` via `isBusy` (`<n> run`), `done` (`<n> done`), `error` (`<n> err`) | Neither `stale` nor `unknown` is counted. The entire footer line is hidden when `busyCount + doneCount + failedCount === 0`. |

Because sidebar counters run over uncapped `items()` while the list renders `visible()` (capped by `maxCandidates` to `MAX_DONE_ROWS = 3` terminal rows when `showCompleted` is `false`), `done` in the header can be larger than the number of visible `[✓]` rows.

## Persisted preferences (`Prefs`)

The OpenCode 2 plugin persists only two booleans through `context.storage.store<Prefs>("prefs", ...)`:

| Key | Default | Meaning | Changed by |
| --- | --- | --- | --- |
| `expanded` | `true` | Whether the child list is expanded under the sidebar counters. | Clicking the `Subagents` header, `h`/`l` while focused, or `Subagents: Toggle monitor`. |
| `showCompleted` | `false` | When `false`, caps `done` + `unknown` rows at `MAX_DONE_ROWS` (`3`); when `true`, shows every child in the family. | `c` while focused, or `Subagents: Toggle completed history`. |

Preference writes go through `mutatePrefs`, which ignores storage promise rejections (`.catch(() => {})`) so UI toggles do not throw if host storage fails.

## Ephemeral in-memory UI state

Everything else in `src/v2/tui.tsx` lives only in memory while the TUI runs:

- **`focused` (`false`)**: enables the bare-key list keymap layer (`j`, `k`, `enter`, `c`, `h`, `l`, `escape`).
- **`selectedID` (`undefined`) and `lastIndex` (`0`)**: ID-anchored keyboard cursor maintained by `src/v2/selection.ts` (`selectionIndex`, `moveSelection`, `selectionTarget`). Tracking by session ID keeps the cursor on the same subagent when rows re-sort on refresh; `lastIndex` is the clamped fallback when that row leaves `visible()`. Both reset when `props.sessionID` changes.
- **`hoveredID` (`undefined`) and `pressedID` (`undefined`)**: pointer state keyed by session ID so list refreshes do not drop hover highlights, and mouse release only navigates when it finishes on the same row where the press began.
- **`tick` (`0`) and `now` (`Date.now()`)**: coalesced refresh counter and 1-second elapsed-time signal.

## Legacy `./runtime` (OpenCode 1)

The legacy OpenCode 1 `./runtime` export (`src/state.ts`) maintains `StatuslineState` (`children`, `countedChildIDs`, `totalExecuted`), reconciles `session`/`subtask`/`tool` sources, prunes terminal rows after 3 days / 1,500 entries, and persists `state.json` and `status.txt`. None of that code runs in `src/v2/`. See [Architecture](./03-architecture.md#legacy-runtime-export-opencode-1).

## Next reading

- [Rendering and deduplication](./06-rendering-and-deduplication.md)
- [Event flow](./04-event-flow.md)
- [Testing strategy](../testing.md)
