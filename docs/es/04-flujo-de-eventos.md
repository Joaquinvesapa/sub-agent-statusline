# Flujo de eventos

En OpenCode 2, el host administra el historial de sesiones, el índice de sesiones hijas, el estado vivo y el catálogo de modelos. Por eso, `src/v2/tui.tsx` no parsea eventos crudos de sesión o mensajes, no ejecuta un pipeline de hidratación por API ni lee la base SQLite de OpenCode. En su lugar, usa `context.data` como única fuente de verdad y escucha `context.data.listen` solo como notificación de cambios.

```txt
Actualizaciones del host OpenCode 2
  ├─ context.data.listen(() => requestRefresh())   [agrupado: 200ms]
  └─ cambio de sesión padre (props.sessionID)
       ├─ limpia selectedID, reinicia lastIndex = 0
       ├─ context.data.session.sync(sessionID)     [sin esperar respuesta]
       └─ requestRefresh()
         ↓
incremento de señal tick()
  ├─ Sidebar: childrenOf(sessionID)
  │    └─ session.family(id) → session.get(id) + session.status?.(id)
  │         → toV2Session → filtrar(parentID) → ordenar(byPriority) → maxCandidates()
  ├─ Footer: allSubagents()
  │    └─ session.list() → session.status?.(id)
  │         → toV2Session → filtrar(parentID) → contadores
  └─ Búsqueda de modelo por fila:
       └─ location.model.list(session.location) → modelLineFor()

Temporizador local en <SidebarSubagents> (ELAPSED_TICK_MS = 1000)
  └─ actualiza now() para que los tiempos activos avancen sin volver a consultar context.data
```

## Notificaciones de cambios y coalescing

Durante `setup(context)`, `src/v2/tui.tsx` registra un único listener en el host:

```ts
const stopEvents = context.data.listen(() => {
  requestRefresh();
});
```

El listener ignora el payload del evento y llama a `requestRefresh()` una vez al finalizar `setup()`, y luego cada vez que `context.data.listen` se dispara.

Como OpenCode puede emitir ráfagas rápidas de actualizaciones mientras los agentes generan salida, `requestRefresh()` limita la frecuencia con `REFRESH_COALESCE_MS` (`200` ms): si pasaron menos de `200` ms desde `lastRefreshAt`, la llamada retorna sin hacer nada; de lo contrario actualiza `lastRefreshAt` e incrementa la señal `tick` de Solid.

Este mecanismo es un throttle de flanco inicial (sin temporizador diferido al final). Si llega una actualización justo después de un refresco y no hay más eventos enseguida, la siguiente notificación de `data.listen` o la sincronización al cambiar de sesión disparará el próximo `tick()`.

## Cambio de sesión y sincronización con el host

`<SidebarSubagents sessionID={input.sessionID} />` ejecuta un `createEffect` cada vez que cambia `props.sessionID`:

1. **Reinicia el cursor**: si `activeSessionID` cambió, limpia `selectedID` (`undefined`) y vuelve `lastIndex` a `0`, ya que la selección del teclado pertenece a la lista de una sola sesión padre.
2. **Solicita sincronización al host**: invoca `context.data.session.sync(sessionID).catch(() => {})` para que el host cargue o actualice esa familia de sesiones en segundo plano.
3. **Dispara una lectura**: llama a `requestRefresh()` para que la sidebar muestre de inmediato lo que el host ya tiene en caché.

No existe un ciclo manual de hidratación ni reproducción de eventos sintéticos: cuando `session.sync(sessionID)` actualiza el store del host, `context.data.listen` despierta al plugin y los memos reactivos se recalculan.

## Lectura desde `context.data`

Ambos slots de UI leen `tick()` dentro de bloques `createMemo`, de modo que cada refresco agrupado recalcula sus vistas con snapshots actuales del host.

| Ruta de lectura | APIs del host consultadas | Alcance | Post-procesamiento |
| --- | --- | --- | --- |
| `childrenOf(sessionID)` | `session.family(sessionID)`, `session.get(id)`, `session.status?.(id)` | Familia de la sesión activa (`<SidebarSubagents>`) | Proyecta con `toV2Session`, conserva entradas con `parentID`, ordena con `byPriority` y limita con `maxCandidates`. |
| `allSubagents()` | `session.list()`, `session.status?.(id)` | Todas las sesiones (`<FooterSummary>`) | Proyecta con `toV2Session`, conserva entradas con `parentID` y calcula los contadores `running` (`isBusy`), `done` y `error`. |
| `modelLine(session)` | `location.model.list(session.location)` | Cada fila visible con `session.model` | Resuelve el nombre visible y la variante opcional mediante `modelLineFor`, con fallback al `model.id` crudo. |

Por qué se filtra `parentID`: `session.family(sessionID)` incluye la propia sesión padre y `session.list()` incluye sesiones raíz. Filtrar con `Boolean(session && session.parentID)` garantiza que solo entren sesiones hijas al monitor.

Por qué `liveStatus` es opcional: `context.data.session.status?.(sessionID)` se invoca con encadenamiento opcional y solo acepta `"running"` o `"idle"`. Si un host omite `session.status`, devuelve `undefined` y `deriveStatus` recurre a `outcome`, `time.idle` o el umbral de inactividad.

## Reloj local de duración transcurrida

La duración de los subagentes activos debe avanzar cada segundo aunque el host no emita eventos nuevos. `<SidebarSubagents>` mantiene una señal local `now` actualizada cada `ELAPSED_TICK_MS` (`1000` ms) y la limpia con `onCleanup`.

Solo `metaFor(item, now())` lee `now()`, por lo que el reloj actualiza el texto de duración sin volver a ejecutar `childrenOf()` ni consultar `context.data`.

## Límites defensivos con el host y limpieza

Cada llamada a `context.data` (`family`, `get`, `list`, `status`, `location.model.list`, `session.sync`) está protegida con `try/catch` o `.catch(() => {})`. Si una API falla o no está lista durante el arranque, el monitor degrada a una lista vacía o `undefined` sin afectar a OpenCode.

Cuando OpenCode descarga el plugin, la función de limpieza devuelta por `setup()` libera todos los recursos:

- ejecuta `stopEvents?.()` para cancelar la suscripción a `context.data.listen`;
- ejecuta `releaseSidebar?.()` y `releaseFooter?.()` para desmontar ambos slots de UI;
- restablece `state.context`, `state.prefs` y `state.setPrefs` a `null`.

## Export legacy `./runtime` (OpenCode 1)

El pipeline de eventos de OpenCode 1 (suscripción a `session.*` y `message.*`, clasificación de fuentes `session`/`subtask`/`tool` y escritura de `state.json`/`status.txt`) solo existe en el export legacy `./runtime` (`src/index.ts`, `src/events.ts`). Consulta [Arquitectura](./03-arquitectura.md#export-legacy-runtime-opencode-1) para ver cómo queda aislado de `src/v2/`.

## Siguiente lectura

- [Modelo de estado y contadores](./05-modelo-de-estado-y-contadores.md)
- [Renderizado y deduplicación](./06-renderizado-y-deduplicacion.md)
- [Arquitectura](./03-arquitectura.md)
