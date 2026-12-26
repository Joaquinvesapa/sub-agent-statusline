# Event flow

In OpenCode 2, the host owns session history, child-session indexing, live status, and model catalogs. Because of that, `src/v2/tui.tsx` does not parse raw session/message events, run an API hydration pipeline, or read OpenCode's SQLite database. Instead, it treats `context.data` as the single source of truth and subscribes to `context.data.listen` purely as a change notification.

```txt
OpenCode 2 host updates
  ├─ context.data.listen(() => requestRefresh())   [coalesced: 200ms]
  └─ parent session switch (props.sessionID)
       ├─ clear selectedID, reset lastIndex = 0
       ├─ context.data.session.sync(sessionID)     [fire-and-forget]
       └─ requestRefresh()
         ↓
tick() signal bump
  ├─ Sidebar: childrenOf(sessionID)
  │    └─ session.family(id) → session.get(id) + session.status?.(id)
  │         → toV2Session → filter(parentID) → sort(byPriority) → maxCandidates()
  ├─ Footer: allSubagents()
  │    └─ session.list() → session.status?.(id)
  │         → toV2Session → filter(parentID) → counts
  └─ Per-row model lookup:
       └─ location.model.list(session.location) → modelLineFor()

Local timer in <SidebarSubagents> (ELAPSED_TICK_MS = 1000)
  └─ bumps now() so running durations tick without re-querying context.data
```

## Change notifications and coalescing

During `setup(context)`, `src/v2/tui.tsx` registers one host listener:

```ts
const stopEvents = context.data.listen(() => {
  requestRefresh();
});
```

It ignores the event payload and calls `requestRefresh()` immediately once during setup, then again whenever `context.data.listen` fires.

Because OpenCode can emit rapid bursts of updates while agents stream output, `requestRefresh()` throttles refreshes using `REFRESH_COALESCE_MS` (`200` ms): if fewer than `200` ms have passed since `lastRefreshAt`, the call returns early; otherwise it updates `lastRefreshAt` and increments the Solid `tick` signal.

This is a leading-edge throttle (there is no trailing timer). If an update arrives right after a refresh and no further event follows immediately, the next `data.listen` notification or parent session sync triggers the next `tick()`.

## Switching sessions and host sync

`<SidebarSubagents sessionID={input.sessionID} />` runs a `createEffect` whenever `props.sessionID` changes:

1. **Reset the cursor**: if `activeSessionID` changed, it clears `selectedID` (`undefined`) and resets `lastIndex` to `0`, because a keyboard selection belongs to one parent session's child list.
2. **Ask the host to sync**: it calls `context.data.session.sync(sessionID).catch(() => {})` so the host loads or refreshes that session family in the background.
3. **Trigger a read**: it calls `requestRefresh()` so the sidebar immediately reflects whatever the host already has cached.

There is no manual hydration loop or synthetic event replay: once `session.sync(sessionID)` populates the host store, `context.data.listen` wakes the plugin and the reactive memos recompute.

## Reading from `context.data`

Both UI slots read `tick()` inside reactive `createMemo` blocks so every coalesced refresh recomputes their views from fresh host snapshots.

| Read path | Host APIs called | Scope | Post-processing |
| --- | --- | --- | --- |
| `childrenOf(sessionID)` | `session.family(sessionID)`, `session.get(id)`, `session.status?.(id)` | Active session family (`<SidebarSubagents>`) | Maps via `toV2Session`, keeps entries with `parentID`, sorts with `byPriority`, then caps via `maxCandidates`. |
| `allSubagents()` | `session.list()`, `session.status?.(id)` | All sessions (`<FooterSummary>`) | Maps via `toV2Session`, keeps entries with `parentID`, computes `running` (`isBusy`), `done`, and `error` counts. |
| `modelLine(session)` | `location.model.list(session.location)` | One visible row with `session.model` | Resolves the display name and optional variant via `modelLineFor`, falling back to raw `model.id`. |

Why `parentID` is filtered: `session.family(sessionID)` includes the parent session itself, and `session.list()` includes root sessions. Filtering on `Boolean(session && session.parentID)` ensures only child sessions enter the monitor.

Why `liveStatus` is optional: `context.data.session.status?.(sessionID)` is called with optional chaining and accepts only `"running"` or `"idle"`. Older or minimal hosts that omit `session.status` simply yield `undefined`, letting `deriveStatus` fall back to `outcome`, `time.idle`, or the stale timeout.

## Local elapsed-time ticker

Running subagent durations should update every second even when the host emits no new session events. `<SidebarSubagents>` maintains a local `now` signal updated on an interval of `ELAPSED_TICK_MS` (`1000` ms) and clears it with `onCleanup`.

Only `metaFor(item, now())` reads `now()`, so ticking updates elapsed text without re-running `childrenOf()` or querying `context.data`.

## Defensive host boundaries and teardown

Every call into `context.data` (`family`, `get`, `list`, `status`, `location.model.list`, `session.sync`) is wrapped in `try/catch` or `.catch(() => {})`. If a host call fails or is unavailable during startup, the monitor degrades to an empty list or `undefined` instead of breaking OpenCode.

When OpenCode unloads the plugin, the cleanup callback returned by `setup()` tears everything down:

- calls `stopEvents?.()` to unsubscribe from `context.data.listen`;
- calls `releaseSidebar?.()` and `releaseFooter?.()` to unmount both UI slots;
- clears `state.context`, `state.prefs`, and `state.setPrefs` back to `null`.

## Legacy `./runtime` (OpenCode 1)

The OpenCode 1 event pipeline (subscribing to `session.*` and `message.*` events, classifying `session`/`subtask`/`tool` sources, and writing `state.json`/`status.txt`) exists only in the legacy `./runtime` export (`src/index.ts`, `src/events.ts`). See [Architecture](./03-architecture.md#legacy-runtime-export-opencode-1) for how it is isolated from `src/v2/`.

## Next reading

- [State model and counters](./05-state-model-and-counters.md)
- [Rendering and deduplication](./06-rendering-and-deduplication.md)
- [Architecture](./03-architecture.md)
