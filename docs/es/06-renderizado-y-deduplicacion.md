# Renderizado y deduplicación

En OpenCode 2 **no se deduplica nada**. El host expone directamente las sesiones hijas reales mediante `context.data.session.family()` y `context.data.session.list()` (filtradas por `parentID`), por lo que no hay filas sintéticas `subtask:*` ni wrappers `tool:*` que fusionar. Cada sesión hija en `context.data` produce como máximo una fila. Este archivo conserva `deduplicacion` en su nombre únicamente para no romper enlaces existentes.

La versión 2 divide el renderizado entre formateo puro en `src/v2/format.ts` (apoyado en `src/text-width.ts`), resolución de tema en `src/v2/theme.ts` y layout Solid/OpenTUI en `src/v2/tui.tsx`.

```txt
items()  [childrenOf() ordenado con byPriority]
  ↓
maxCandidates(items, showCompleted, MAX_DONE_ROWS = 3)
  ↓
visible()  ──▶  <SidebarSubagents>  [src/v2/tui.tsx]
                  ├─ línea 1:  cursor + statusMarker + wrapLabel(labelFor, LABEL_WIDTH = 29, 2)[0]
                  ├─ línea 2?: LABEL_INDENT + wrapLabel(...)[1]
                  ├─ meta:     metaFor(item, now)            [    ↳ <reloj> duración [<monedas> tok]]
                  └─ modelo?:  modelLineFor(item, catalog)   [    <nombre> [· <variante>]]
                      └─ ancho de columnas y truncado vía src/text-width.ts
                      └─ colores vía resolveColor(context.theme, THEME_TOKENS)
```

## Ordenamiento y límite de visibilidad

Antes de que las filas lleguen al JSX, `src/v2/reconcile.ts` decide qué aparece y en qué orden:

- **Prioridad (`byPriority`)**: primero el trabajo activo (`running` > `stale` > `error`) y al final las filas terminales (`done` y `unknown`). Los empates se resuelven por `time.updated` más reciente primero.
- **Límite de completadas (`maxCandidates`)**: cuando `prefs.showCompleted` es `false`, todas las filas `running`, `stale` y `error` permanecen visibles mientras las terminales (`done` y `unknown` juntas) se limitan a `MAX_DONE_ROWS` (`3`). Activar el historial de completados (`c` o `Subagents: Toggle completed history`) quita el límite y muestra todas las hijas de la familia.

El límite solo filtra `visible()`. Los contadores del encabezado de la sidebar siguen reflejando todo `items()`.

## Anatomía de la sidebar (`<SidebarSubagents>`)

`<SidebarSubagents>` se monta en el slot `sidebar.content` y se renderiza siempre, incluso con cero subagentes, para mantener visibles el encabezado y los contadores:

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

- **Encabezado**: fila clicable que alterna `prefs.expanded`, mostrando `▼` (`SIDEBAR_ARROW_EXPANDED`) o `▶` (`SIDEBAR_ARROW_COLLAPSED`) antes de `Subagents`, más `●` (`FOCUS_INDICATOR`) cuando tiene foco.
- **Contadores**: `● <n> run · ✓ <n> done · ✕ <n> err`, con una línea adicional `◐ <n> stale` solo cuando `stale > 0`.
- **Filas** (visibles solo si `prefs.expanded` es `true`): hasta 4 líneas por hija — línea principal (cursor de teclado `›` = `CURSOR_MARKER` o espacio, `statusMarker` entre corchetes y línea 1 del título), segunda línea opcional con sangría `LABEL_INDENT` (`"    "`, 4 espacios), línea meta (`metaFor`) y línea de modelo opcional (`modelLineFor`).
- **Ayuda de foco**: `j/k · enter · c · h/l · esc`, visible solo cuando `focused()` es `true`.

## Reglas de formato y cálculo de ancho

El slot `sidebar.content` de OpenCode 2 no publica su ancho, así que `src/v2/format.ts` fija un presupuesto de `SIDEBAR_ROW_WIDTH = 34` columnas y `LABEL_WIDTH = SIDEBAR_ROW_WIDTH - 5` (`29` columnas) para ajustar las filas de forma controlada en lugar de dejar que el renderizador corte palabras en una columna arbitraria.

| Elemento | Fuente | Comportamiento |
| --- | --- | --- |
| Marcador de estado | `statusMarker` | `[ ]` (`running`), `[~]` (`stale`), `[x]` (`error`), `[✓]` (`done`), `[-]` (`unknown`). |
| Etiqueta | `labelFor`, `wrapLabel` | Usa `title` y añade ` (<agent>)` solo si `agent` no está vacío, no es `"code"` y no figura ya en `title` (sin distinguir mayúsculas). Sin título, usa `agent` o `"subagent"`. Ajusta por límite de palabra hasta 2 líneas y aplica elipsis (`…`) en la segunda línea a `LABEL_WIDTH`. |
| Duración | `elapsedFor`, `formatDuration` | `MM:SS` debajo de 1 hora, `HH:MM:SS` a partir de 1 hora; valores negativos o ausentes se fijan en `00:00`. Avanza hasta `now` solo mientras `deriveStatus` es `"running"`; en otro caso se congela en `time.idle ?? time.updated ?? now` (V2 escribe `created` y `updated` con milisegundos de diferencia, por lo que usar solo `time.updated` mostraría `00:00` al finalizar). |
| Tokens | `resolveTokensTotal`, `tokensFor`, `metaFor` | Suma `tokens.input + tokens.output` y se omite si falta o es `<= 0`. Formatea `<n> tok` (separadores `en-US`) debajo de 1.000.000 y `<x.x>M tok` desde 1.000.000. Usa los glifos Nerd Font `CLOCK_ICON` (`\u{f017}`) y `TOKEN_ICON` (`\u{f51e}`). V2 no muestra porcentaje de contexto. |
| Línea de modelo | `modelLineFor` | Busca `session.model` en `context.data.location.model.list(session.location)` coincidiendo en `providerID` y en `id` o `modelID`, con fallback al `model.id` crudo. Añade ` · <variant>` si existe, agrega `LABEL_INDENT` y recorta con elipsis a `LABEL_WIDTH`. |
| Ancho en columnas | `src/text-width.ts` | `textColumns`, `takeColumns` y `truncateToColumns` cuentan caracteres CJK/emoji anchos como 2 columnas y marcas combinantes, ZWJ y caracteres de control como 0, manteniendo el texto dentro de `SIDEBAR_ROW_WIDTH`. |

## Footer de inicio (`<FooterSummary>`)

`<FooterSummary>` se monta en `home.footer.status` y recorre `allSubagents()` en todas las sesiones:

```txt
↳ 1 run · 2 done · 0 err
```

Cuando `busyCount + doneCount + failedCount === 0`, no renderiza nada. Su color es `themeColor("error")` si `failedCount > 0`, y `themeColor("running")` en caso contrario.

## Colores de tema y resaltado por interacción

`src/v2/theme.ts` define siete roles semánticos en `THEME_TOKENS` (`header`, `muted`, `selected`, `running`, `done`, `error`, `stale`), cada uno apuntando a una ruta de `ResolvedTheme` de `@opencode/theme` con fallback hexadecimal:

- `themeColor()` invoca `resolveColor(state.context?.theme, ...)` en cada render en lugar de cachearlo al montar, de modo que los cambios de tema se reflejan al instante.
- Los objetos `RGBA` de OpenTUI se validan por forma mediante su propiedad `buffer` (`ArrayBuffer.isView` o `Array.isArray`) en vez de `instanceof RGBA`, porque el host puede cargar su propia copia de `@opentui/core`.
- Pasar el puntero sobre una fila (`hoveredID() === item.id`) o seleccionarla con el teclado (`isCursor()`) activa `isActive`, resaltando sus líneas de título, meta y modelo con el color `header`. Solo el cursor de teclado muestra el marcador `›` en color `selected`.

## Export legacy `./runtime` (OpenCode 1)

En el export legacy `./runtime` (`src/render.ts`), `collapseSubagentWorkItems()` deduplicaba entradas `tool:*`, `subtask:*` y `ses_*` en una sola fila visible, y `renderStatusLine()` emitía texto ANSI para `status.txt` (controlado por `NO_COLOR=1` y `OPENCODE_SUBAGENT_STATUSLINE_COLOR=0`). `src/v2/` no importa nada de `src/render.ts`.

## Siguiente lectura

- [Interfaz TUI](./07-interfaz-tui.md)
- [Modelo de estado y contadores](./05-modelo-de-estado-y-contadores.md)
- [Desarrollo y testing](./09-desarrollo-y-testing.md)
