# Rendering and deduplication

In OpenCode 2, **nothing is deduplicated**. The host exposes real child sessions directly via `context.data.session.family()` and `context.data.session.list()` (filtered by `parentID`), so there are no synthetic `subtask:*` or `tool:*` wrapper rows to merge. One child session in `context.data` produces at most one row. This file keeps `deduplication` in its filename only so existing links do not break.

Version 2 splits rendering into pure formatting in `src/v2/format.ts` (using `src/text-width.ts`), theme resolution in `src/v2/theme.ts`, and Solid/OpenTUI layout in `src/v2/tui.tsx`.

```txt
items()  [childrenOf() sorted by byPriority]
  ↓
maxCandidates(items, showCompleted, MAX_DONE_ROWS = 3)
  ↓
visible()  ──▶  <SidebarSubagents>  [src/v2/tui.tsx]
                  ├─ line 1:   cursor + statusMarker + wrapLabel(labelFor, LABEL_WIDTH = 29, 2)[0]
                  ├─ line 2?:  LABEL_INDENT + wrapLabel(...)[1]
                  ├─ meta:     metaFor(item, now)            [    ↳ <clock> elapsed [<coins> tok]]
                  └─ model?:   modelLineFor(item, catalog)   [    <name> [· <variant>]]
                      └─ column width & truncation via src/text-width.ts
                      └─ colors via resolveColor(context.theme, THEME_TOKENS)
```

## Ordering and visibility capping

Before rows reach JSX, `src/v2/reconcile.ts` controls what appears and in what order:

- **Priority (`byPriority`)**: active work comes first (`running` > `stale` > `error`), followed by terminal rows (`done` and `unknown`). Ties break by most recent `time.updated` descending.
- **Completed cap (`maxCandidates`)**: when `prefs.showCompleted` is `false`, every `running`, `stale`, and `error` row stays visible while terminal rows (`done` and `unknown` combined) are capped at `MAX_DONE_ROWS` (`3`). Toggling completed history (`c` or `Subagents: Toggle completed history`) lifts the cap and renders all children in the session family.

Capping only filters `visible()`. The sidebar header counters still reflect all `items()`.

## Sidebar anatomy (`<SidebarSubagents>`)

`<SidebarSubagents>` mounts into the `sidebar.content` slot and always renders, even with zero subagents, so the header and counters remain readable at a glance:

```txt
▼ Subagents ●
● 1 run · ✓ 2 done · ✕ 0 err
› [ ] Review auth changes (explore)
    ↳  00:42  1,200 tok
    Claude Opus · high
  [✓] Run unit tests
    ↳  01:10
j/k · enter · c · h/l · esc
```

- **Header**: clickable row toggling `prefs.expanded`, showing `▼` (`SIDEBAR_ARROW_EXPANDED`) or `▶` (`SIDEBAR_ARROW_COLLAPSED`) before `Subagents`, plus `●` (`FOCUS_INDICATOR`) while focused.
- **Counters**: `● <n> run · ✓ <n> done · ✕ <n> err`, with an extra `◐ <n> stale` line only when `stale > 0`.
- **Rows** (shown only when `prefs.expanded` is `true`): up to 4 lines per child — primary label line (keyboard cursor `›` = `CURSOR_MARKER` or space, bracketed `statusMarker`, and line 1 of the label), optional wrapped line 2 indented by `LABEL_INDENT` (`"    "`, 4 spaces), meta line (`metaFor`), and optional model line (`modelLineFor`).
- **Focus hint**: `j/k · enter · c · h/l · esc`, shown only when `focused()` is `true`.

## Formatting rules and width math

OpenCode 2's `sidebar.content` slot does not publish its width, so `src/v2/format.ts` budgets `SIDEBAR_ROW_WIDTH = 34` columns and `LABEL_WIDTH = SIDEBAR_ROW_WIDTH - 5` (`29` columns) so rows wrap deliberately instead of letting the renderer break mid-word.

| Piece | Source | Behavior |
| --- | --- | --- |
| Status marker | `statusMarker` | `[ ]` (`running`), `[~]` (`stale`), `[x]` (`error`), `[✓]` (`done`), `[-]` (`unknown`). |
| Label | `labelFor`, `wrapLabel` | Uses `title`, appends ` (<agent>)` only if `agent` is non-empty, not `"code"`, and not already mentioned in `title` (case-insensitive). Empty title falls back to `agent` or `"subagent"`. Wraps at word boundaries up to 2 lines and hard-ellipsizes (`…`) line 2 to `LABEL_WIDTH`. |
| Elapsed time | `elapsedFor`, `formatDuration` | `MM:SS` under 1 hour, `HH:MM:SS` at or above 1 hour; negative or missing input clamps to `00:00`. Ticks to `now` only while `deriveStatus` is `"running"`; otherwise freezes at `time.idle ?? time.updated ?? now` (V2 writes `created` and `updated` milliseconds apart, so `time.updated` alone would freeze finished rows at `00:00`). |
| Tokens | `resolveTokensTotal`, `tokensFor`, `metaFor` | Sums `tokens.input + tokens.output` and omits the field when missing or `<= 0`. Formats `<n> tok` (`en-US` separators) under 1,000,000 and `<x.x>M tok` at or above 1,000,000. Prefixed with Nerd Font glyphs `CLOCK_ICON` (`\u{f017}`) and `TOKEN_ICON` (`\u{f51e}`). Context percentages are not rendered in V2. |
| Model line | `modelLineFor` | Looks up `session.model` in `context.data.location.model.list(session.location)` matching `providerID` and either `id` or `modelID`, falling back to raw `model.id`. Appends ` · <variant>` when set, indents by `LABEL_INDENT`, and ellipsizes to `LABEL_WIDTH`. |
| Column width | `src/text-width.ts` | `textColumns`, `takeColumns`, and `truncateToColumns` count wide CJK/emoji codepoints as 2 columns and combining marks, ZWJ, and control characters as 0, keeping wide text inside `SIDEBAR_ROW_WIDTH`. |

## Home footer (`<FooterSummary>`)

`<FooterSummary>` mounts into `home.footer.status` and scans `allSubagents()` across every session:

```txt
↳ 1 run · 2 done · 0 err
```

When `busyCount + doneCount + failedCount === 0`, it renders nothing. Its foreground color is `themeColor("error")` when `failedCount > 0`, and `themeColor("running")` otherwise.

## Theme colors and interaction highlights

`src/v2/theme.ts` defines seven semantic roles in `THEME_TOKENS` (`header`, `muted`, `selected`, `running`, `done`, `error`, `stale`), each pointing to an `@opencode/theme` `ResolvedTheme` path with a hex fallback:

- `themeColor()` calls `resolveColor(state.context?.theme, ...)` on every render rather than caching at mount, so switching themes updates rows immediately.
- OpenTUI `RGBA` objects are duck-typed via their `buffer` property (`ArrayBuffer.isView` or `Array.isArray`) instead of `instanceof RGBA`, because the host can load a separate `@opentui/core` copy.
- Hovering a row (`hoveredID() === item.id`) or targeting it with the keyboard cursor (`isCursor()`) sets `isActive`, brightening its label, meta, and model lines to `header` color. Only the keyboard cursor displays the `›` marker in `selected` color.

## Legacy `./runtime` (OpenCode 1)

In the legacy `./runtime` export (`src/render.ts`), `collapseSubagentWorkItems()` deduplicated `tool:*`, `subtask:*`, and `ses_*` entries into one visible row, and `renderStatusLine()` emitted ANSI text for `status.txt` (controlled by `NO_COLOR=1` and `OPENCODE_SUBAGENT_STATUSLINE_COLOR=0`). None of `src/render.ts` is imported by `src/v2/`.

## Next reading

- [TUI interface](./07-tui-interface.md)
- [State model and counters](./05-state-model-and-counters.md)
- [Development and testing](./09-development-and-testing.md)
