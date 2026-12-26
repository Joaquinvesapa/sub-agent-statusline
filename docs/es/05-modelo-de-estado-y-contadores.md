# Modelo de estado y contadores

En OpenCode 2, el host es dueño de los registros de sesión, por lo que el plugin no mantiene un `StatuslineState` paralelo, no escribe `state.json` ni `status.txt`, ni acumula un contador `totalExecuted`. En su lugar, `src/v2/` divide el estado en tres capas pequeñas:

1. **Snapshots de sesión de solo lectura (`V2Session`)** proyectados desde `context.data` en cada refresco.
2. **Dos preferencias de UI persistidas (`Prefs`)** guardadas mediante `context.storage.store("prefs", ...)`.
3. **Señales efímeras de TUI** para foco, selección por teclado, puntero y relojes.

```txt
context.data (host) ──▶ snapshot V2Session (solo lectura)
                          ↓
                    deriveStatus(session, now)   [src/v2/reconcile.ts]
                          ↓
              ┌───────────┴───────────┐
              ▼                       ▼
     Contadores en sidebar    Contadores en footer
    (familia activa, sin      (todas las sesiones:
     límite: run, done,        run vía isBusy, done, err)
     err, stale)
```

## Snapshot `V2Session`

`src/v2/tui.tsx` proyecta los objetos de sesión del host hacia el tipo estructural `V2Session` definido en `src/v2/reconcile.ts`:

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

Detalles clave para contribuidores:

- **Identificación de hijas**: solo las sesiones con un `parentID` definido entran al monitor. Cada fila visible corresponde a un ID de sesión real de OpenCode 2 (`id`).
- **Estado vivo**: `live` se completa por separado con `context.data.session.status?.(id)` porque los timestamps y `outcome` de `Session.Info` por sí solos no indican si una hija sigue ejecutándose.
- **Tokens**: `resolveTokensTotal` en `src/v2/format.ts` suma `tokens.input + tokens.output` cuando al menos uno es numérico (no lee `tokens.total`).
- **Marcas de tiempo**: `time.{created,updated,idle}` son milisegundos epoch crudos.

## Invariantes de derivación de estado (`deriveStatus`)

La tabla completa de precedencia de 5 pasos y marcadores está en [Arquitectura](./03-arquitectura.md#cómo-se-calcula-el-estado-de-una-sesión-hija). Cuatro reglas sutiles en `src/v2/reconcile.ts` explican por qué `deriveStatus(session, now)` está diseñado así:

- **Las hijas reanudadas siguen en `running`**: una sesión hija completada que se reanuda conserva su `outcome` y `time.idle` previos mientras vuelve a ejecutarse. Verificar `session.live === "running"` primero garantiza que reporte `"running"`, cuente como activa y retome el avance del temporizador.
- **Inactiva sin `outcome` es `unknown`, nunca `stale`**: filas antiguas o procesos interrumpidos pueden reportar `live === "idle"` o tener `time.idle` sin `outcome`. Tratarlas como `"unknown"` terminal evita inventar subagentes `stale` o `running` al reabrir sesiones viejas.
- **El fallback por tiempo es el último recurso**: `STALE_RUNNING_MS` (`10 * 60_000`, 10 minutos) aplica solo cuando `live` es `undefined` y no existen `outcome` ni `time.idle`. Compara `now - (time.updated ?? time.created) > STALE_RUNNING_MS`, por lo que exactamente en el límite de 10 minutos permanece en `"running"`.
- **`isBusy` excluye `stale`**: `isBusy(session, now)` devuelve `true` solo para `"running"`. Como `"stale"` es una inferencia basada en inactividad, excluirlo evita inflar el contador `run` del footer.

## Contadores en vivo: sidebar vs footer de inicio

Los contadores se calculan directamente desde los snapshots actuales del host en cada refresco; no se persiste ni acumula nada sobre sesiones eliminadas.

| Superficie | Alcance | Estados contados | Reglas de omisión y visibilidad |
| --- | --- | --- | --- |
| `<SidebarSubagents>` | `childrenOf(props.sessionID)` (todas las hijas de la sesión padre activa, **antes** del límite de filas) | `running` (`● <n> run`), `done` (`✓ <n> done`), `error` (`✕ <n> err`), `stale` (`◐ <n> stale`) | La línea `stale` solo aparece cuando `stale > 0`; `unknown` no se cuenta. El encabezado y la línea principal siempre se muestran, incluso en `0`. |
| `<FooterSummary>` | `allSubagents()` (todas las sesiones hijas en OpenCode) | `running` vía `isBusy` (`<n> run`), `done` (`<n> done`), `error` (`<n> err`) | No cuenta `stale` ni `unknown`. Toda la línea se oculta cuando `busyCount + doneCount + failedCount === 0`. |

Como los contadores de la sidebar operan sobre `items()` sin recorte mientras la lista muestra `visible()` (limitado por `maxCandidates` a `MAX_DONE_ROWS = 3` filas terminales cuando `showCompleted` es `false`), el valor de `done` en el encabezado puede ser mayor que la cantidad de filas `[✓]` visibles.

## Preferencias persistidas (`Prefs`)

El plugin de OpenCode 2 solo persiste dos booleanos mediante `context.storage.store<Prefs>("prefs", ...)`:

| Clave | Valor por defecto | Significado | Cómo cambia |
| --- | --- | --- | --- |
| `expanded` | `true` | Indica si la lista de hijas está desplegada debajo de los contadores. | Clic en el encabezado `Subagents`, `h`/`l` con foco o `Subagents: Toggle monitor`. |
| `showCompleted` | `false` | En `false`, limita las filas `done` + `unknown` a `MAX_DONE_ROWS` (`3`); en `true`, muestra todas las hijas de la familia. | `c` con foco o `Subagents: Toggle completed history`. |

Las escrituras pasan por `mutatePrefs`, que descarta rechazos de la promesa de almacenamiento (`.catch(() => {})`) para que los controles de UI no lancen errores si el almacenamiento del host falla.

## Estado efímero en memoria

El resto del estado en `src/v2/tui.tsx` vive únicamente en memoria mientras la TUI está abierta:

- **`focused` (`false`)**: habilita la capa de teclas simples de la lista (`j`, `k`, `enter`, `c`, `h`, `l`, `escape`).
- **`selectedID` (`undefined`) y `lastIndex` (`0`)**: cursor de teclado anclado por ID que gestiona `src/v2/selection.ts` (`selectionIndex`, `moveSelection`, `selectionTarget`). Seguir el ID de sesión evita que el cursor salte a otro subagente cuando la lista se reordena al refrescar; `lastIndex` actúa como respaldo acotado si esa fila desaparece de `visible()`. Ambos se reinician al cambiar `props.sessionID`.
- **`hoveredID` (`undefined`) y `pressedID` (`undefined`)**: estado del puntero indexado por ID de sesión para que los refrescos no pierdan el resaltado al pasar el cursor y la navegación ocurra solo si el botón se suelta sobre la misma fila donde se presionó.
- **`tick` (`0`) y `now` (`Date.now()`)**: contador de refresco agrupado y señal de reloj de 1 segundo.

## Export legacy `./runtime` (OpenCode 1)

El export legacy `./runtime` de OpenCode 1 (`src/state.ts`) mantiene `StatuslineState` (`children`, `countedChildIDs`, `totalExecuted`), reconcilia fuentes `session`/`subtask`/`tool`, poda filas terminales a los 3 días / 1.500 entradas y persiste `state.json` y `status.txt`. Nada de ese código se ejecuta en `src/v2/`. Consulta [Arquitectura](./03-arquitectura.md#export-legacy-runtime-opencode-1).

## Siguiente lectura

- [Renderizado y deduplicación](./06-renderizado-y-deduplicacion.md)
- [Flujo de eventos](./04-flujo-de-eventos.md)
- [Estrategia de testing](../testing.md)
