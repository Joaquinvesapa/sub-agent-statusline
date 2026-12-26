# Arquitectura

`opencode-subagent-statusline` 2.x es un plugin TUI para OpenCode 2 implementado en `src/v2/`. En lugar de parsear logs de eventos o mantener una base paralela de sesiones, el plugin lee las sesiones hijas directamente desde el host de OpenCode 2 (`context.data`), calcula el estado y las filas de cada subagente en módulos puros y monta dos slots de UI con Solid/OpenTUI.

```txt
Host OpenCode 2
  ├─ context.data.session.{family,get,list,status,sync}
  ├─ context.data.location.model.list
  ├─ context.data.listen (señal de cambios)
  ├─ context.theme (ResolvedTheme)
  └─ context.storage.store ("prefs")
        ↓
src/v2/tui.tsx  ──▶  src/v2/reconcile.ts  (deriveStatus, byPriority, maxCandidates)
                ──▶  src/v2/format.ts     (títulos, duración, tokens, línea de modelo, wrapLabel)
                        └─ src/text-width.ts (ancho en columnas de terminal)
                ──▶  src/v2/selection.ts  (cursor de teclado anclado por ID)
                ──▶  src/v2/theme.ts      (resolución de tokens de tema + fallbacks)
        ↓
  ├─ sidebar.content    → <SidebarSubagents /> + capas de keymap
  └─ home.footer.status → <FooterSummary />
```

## Entrypoints

`package.json` publica cuatro rutas de export respaldadas por tres bundles compilados con `tsup.config.ts`:

| Entrypoint | Fuente | Salida compilada | Rol |
| --- | --- | --- | --- |
| `opencode-subagent-statusline` (`.`) | `src/v2/index.ts` | `dist/tui.js` + `dist/tui.d.ts` | Plugin TUI principal para OpenCode 2. |
| `opencode-subagent-statusline/tui` | `src/v2/index.ts` | `dist/tui.js` + `dist/tui.d.ts` | Alias explícito del plugin TUI para OpenCode 2. |
| `opencode-subagent-statusline/server` | `src/v2/server.ts` | `dist/server.js` + `dist/server.d.ts` | Stub de servidor sin efecto para el rol de servidor de OpenCode 2. |
| `opencode-subagent-statusline/runtime` | `src/index.ts` | `dist/index.js` + `dist/index.d.ts` | Runtime legacy basado en archivos para OpenCode 1 (`state.json` / `status.txt`). |

El cargador de plugins de OpenCode 2 espera un único export `default` creado con `Plugin.define(...)` y rechaza exports nombrados adicionales en los entrypoints. Tanto `src/v2/index.ts` como `src/v2/server.ts` respetan esta regla exportando únicamente `default`.

## Mapa de módulos (`src/v2/`)

| Archivo | Responsabilidad |
| --- | --- |
| `src/v2/index.ts` | Entrypoint de la raíz del paquete (`.`) y `./tui`; re-exporta solo el `default` de `src/v2/tui.tsx` sin exports nombrados extra. |
| `src/v2/plugin-id.ts` | Define `PLUGIN_ID = "subagent-monitor"` en un módulo propio para que `server.ts` lo comparta sin importar OpenTUI ni Solid. |
| `src/v2/server.ts` | Entrypoint `./server`; registra `PLUGIN_ID` mediante `@opencode/plugin` con un `setup()` vacío para que el proceso servidor de OpenCode 2 no haga fallback al bundle TUI. |
| `src/v2/tui.tsx` | Plugin TUI para OpenCode 2: `setup(context)`, coalescing de eventos (`200ms`), preferencias persistidas (`expanded`, `showCompleted`), `<SidebarSubagents>`, `<FooterSummary>`, interacción con mouse y capas de keymap. |
| `src/v2/reconcile.ts` | Derivación pura de estado de `V2Session` (`deriveStatus`, `isBusy`), ordenamiento por prioridad (`byPriority`) y límite de filas terminales (`maxCandidates`). |
| `src/v2/format.ts` | Formateo puro de filas: marcadores de estado, títulos con sufijo de agente, tiempo transcurrido, conteo compacto de tokens, búsqueda de modelo/variante y ajuste de líneas por columnas. |
| `src/v2/selection.ts` | Seguimiento del cursor anclado por ID de sesión (`selectionIndex`, `moveSelection`, `selectionTarget`) para que la selección siga al subagente aunque la lista se reordene. |
| `src/v2/theme.ts` | Resolución de tokens semánticos de `@opencode/theme` (`THEME_TOKENS`, `resolveColor`) con detección duck-typed de RGBA y fallbacks hexadecimales. |

Helper compartido fuera de `src/v2/`:

- `src/text-width.ts` — Utilidades de ancho en columnas de terminal (`textColumns`, `takeColumns`, `truncateToColumns`) para ASCII, caracteres CJK/full-width, emojis y marcas combinantes. Lo usan `src/v2/format.ts` y el runtime legacy.

## Cómo se calcula el estado de una sesión hija

OpenCode 2 expone filas de sesión con marcas de tiempo `time.{created,updated,idle}`, un `outcome` terminal opcional (`succeeded | failed | interrupted`) y estado vivo mediante `context.data.session.status?.(id)` (`"running" | "idle"`).

`src/v2/tui.tsx` proyecta cada sesión hija (entradas con `parentID`) en un snapshot `V2Session` y lo pasa a `deriveStatus(session, now)` en `src/v2/reconcile.ts`. El estado se resuelve con precedencia estricta:

1. **Sesión ausente** → `unknown`.
2. **Estado vivo `running`** (`session.live === "running"`) → `running`. El estado vivo prevalece sobre cualquier `outcome` previo (por ejemplo, una sesión hija completada que fue reanudada) y no depende de cuánto tiempo lleve sin actividad.
3. **`outcome` registrado** → `done` si `outcome === "succeeded"`, o `error` si `outcome` es `"failed"` o `"interrupted"`.
4. **Finalizada sin `outcome`** (`session.live === "idle"` o `session.time?.idle !== undefined`) → `unknown`. Se considera terminal, nunca `stale`.
5. **Fallback por tiempo** (solo cuando el host no expone estado vivo y no hay `outcome` ni `time.idle`): compara `now - (time.updated ?? time.created)` contra `STALE_RUNNING_MS` (10 minutos). Estrictamente mayor a 10 minutos → `stale`; en caso contrario → `running`.

| Estado derivado | Marcador | Activo (`isBusy`) | Prioridad | Contador en sidebar | Limitado si el historial está oculto |
| --- | --- | --- | --- | --- | --- |
| `running` | `[ ]` | Sí | 0 (primero) | `run` | No |
| `stale` | `[~]` | No | 1 | `stale` (solo si > 0) | No |
| `error` | `[x]` | No | 2 | `err` | No |
| `done` | `[✓]` | No | 3 | `done` | Sí (máx. 3 junto con `unknown`) |
| `unknown` | `[-]` | No | 3 | No cuenta | Sí (máx. 3 junto con `done`) |

El ordenamiento, el límite de filas y la duración derivan directamente de `deriveStatus`:

- **Ordenamiento (`byPriority`)**: trabajo activo primero (`running` > `stale` > `error`), filas terminales al final (`done` / `unknown`); los empates se resuelven por `time.updated` más reciente primero.
- **Límite (`maxCandidates`)**: cuando `prefs.showCompleted` es `false`, todas las filas `running`, `stale` y `error` permanecen visibles mientras que las filas terminales (`done` y `unknown`) se limitan a `3` (`MAX_DONE_ROWS`).
- **Duración (`elapsedFor`)**: avanza hasta `now` (actualizado cada `1000ms`) solo mientras `deriveStatus` es `running`; para el resto de los estados queda congelada en `time.idle ?? time.updated ?? now`.

## Ciclo de vida TUI, slots e interacción

`src/v2/tui.tsx` registra `PLUGIN_ID` (`"subagent-monitor"`) con `Plugin.define` de `@opencode/plugin/tui`:

- **Preferencias**: persistidas con `context.storage.store<Prefs>("prefs", { initial: { expanded: true, showCompleted: false } })`.
- **Reactividad**: `context.data.listen` dispara un refresco agrupado (`REFRESH_COALESCE_MS = 200`). Al cambiar de sesión se llama a `context.data.session.sync(sessionID)` y se reinicia el cursor para la nueva sesión padre.
- **Slots de UI**:
  - `sidebar.content` monta `<SidebarSubagents sessionID={input.sessionID} />`, que muestra las hijas de la sesión actual (`context.data.session.family(sessionID)`), sus contadores, etiquetas formateadas (hasta 2 líneas dentro de `SIDEBAR_ROW_WIDTH = 34`), duración, tokens opcionales (`tokens.input + tokens.output`) y línea opcional de modelo/variante consultada en `context.data.location.model.list(session.location)`.
  - `home.footer.status` monta `<FooterSummary />`, que recorre `context.data.session.list()` en todas las sesiones y muestra `↳ <run> run · <done> done · <err> err` cuando algún contador es mayor a cero.
- **Mouse**: hacer clic en el encabezado alterna `expanded`; pasar el cursor resalta la fila por ID de sesión; abrir una sesión (`context.ui.router.navigate`) solo ocurre si `mouseDown` y `mouseUp` suceden sobre la misma fila.
- **Capas de keymap**: se registran dentro de `<SidebarSubagents>` (no en `setup()`) porque `context.keymap.layer` necesita contexto de componente Solid:
  - Capa global (`mode: "global"`, prioridad `100`): `<leader>z` (`Toggle subagent list focus`) y dos comandos solo de paleta (`bind: false`): `Subagents: Toggle completed history` y `Subagents: Toggle monitor`.
  - Capa de lista en modo base (sin `mode`, `enabled: focused`, prioridad `100`): `j`, `k`, `enter`, `c`, `h`, `l`, `escape`. Las teclas simples quedan inactivas sin foco o mientras haya un diálogo/modal abierto.
- **Colores de tema**: `resolveColor` lee `context.theme` en cada render para acompañar cambios de tema en vivo. Los objetos RGBA se detectan por forma (`buffer` tipado o array) en vez de `instanceof RGBA`, ya que el host puede cargar su propia instancia de `@opentui/core`.
- **Limpieza**: `setup()` devuelve una función de cierre que detiene `data.listen`, libera ambos slots y limpia las referencias a nivel de módulo.

## Build y configuración

`tsup.config.ts` ejecuta dos builds ESM + `.d.ts` con destino `node22`:

1. `src/v2/index.ts` y `src/v2/server.ts` → `dist/tui.{js,d.ts}` y `dist/server.{js,d.ts}`, compilando JSX con `esbuild-plugin-solid` en modo Solid `universal` (`moduleName: "@opentui/solid"`) y dejando externas las dependencias peer del host (`@opencode/plugin`, `@opencode/plugin/tui`, `@opencode/theme`, `@opentui/core`, `@opentui/solid`, `solid-js`).
2. `src/index.ts` → `dist/index.{js,d.ts}` para el export legacy `./runtime`.

| Archivo | Rol |
| --- | --- |
| `package.json` | Exports del paquete, scripts, Node `>=22.13`, `pnpm@11.2.2` y rangos peer de OpenCode 2 / OpenTUI. |
| `tsup.config.ts` | Configuración de build dual para V2 (`tui`, `server`) y `./runtime` legacy (`index`). |
| `tsconfig.json` | Configuración TypeScript estricta (`NodeNext`, `ES2022`, `jsxImportSource: "@opentui/solid"`). |
| `tsconfig.test.json` | Configuración TypeScript que extiende `tsconfig.json` para tests. |
| `vitest.config.ts` | Runner de Vitest, `test/setup.ts` y configuración de cobertura V8. |
| `.github/workflows/ci.yml` | CI en PR y `main`: instalación con lockfile (`--ignore-scripts`), typecheck, tests, auditoría de producción, pack dry-run y pruebas limpias de resolución de peers con npm. |

## Tests como contrato de arquitectura

Los módulos puros de V2 y los contratos con el host están cubiertos por suites Vitest co-localizadas en `src/v2/` (`reconcile.test.ts`, `format.test.ts`, `selection.test.ts`, `theme.test.ts`, `server.test.ts`, `tui.test.ts`, `peer-range.test.ts`) más `src/text-width.test.ts`. El renderizado visual completo contra un host OpenCode/OpenTUI real se valida con pruebas manuales en lugar de snapshots E2E.

Consultá [`docs/testing.md`](../testing.md) para ver el mapa completo de tests y comandos.

## Export legacy `./runtime` (OpenCode 1)

Los archivos `src/*.ts` (excepto `src/text-width.ts`) y el export `opencode-subagent-statusline/runtime` (`dist/index.js`, compilado desde `src/index.ts`) corresponden al runtime legacy basado en archivos de OpenCode 1. Ese camino usa `@opencode-ai/plugin` (v1) para procesar eventos V1 (`src/events.ts`), mantener `StatuslineState` (`src/state.ts`, `src/reconcile.ts`, `src/subagent-classification.ts`), renderizar líneas textuales (`src/render.ts`, `src/i18n.ts`) y persistir `state.json` y `status.txt`.

`./runtime` se conserva únicamente por compatibilidad con OpenCode 1 y diagnósticos basados en archivos; el plugin de OpenCode 2 en `src/v2/` no lo importa ni lo ejecuta. El plugin TUI legacy de OpenCode 1 vive en la rama `v1` (`opencode-subagent-statusline@1.3.1` / `@legacy`).

## Siguiente lectura

- [Estrategia de testing](../testing.md)
- [Interfaz TUI](./07-interfaz-tui.md)
- [Desarrollo y testing](./09-desarrollo-y-testing.md)
