# Solución de problemas

Esta guía junta problemas comunes al instalar, usar o desarrollar `opencode-subagent-statusline`.

La estrategia general:

> Primero verificá que OpenCode esté cargando el plugin correcto. Después mirá eventos, estado, cache y datos disponibles.

## El plugin no aparece

### 1. Revisá la configuración TUI

Archivo usual (OpenCode 2):

```txt
~/.config/opencode/cli.json
```

Configuración mínima:

```json
{
  "$schema": "https://opencode.ai/v2/cli.json",
  "plugins": ["opencode-subagent-statusline"]
}
```

Si usás build local (directorio con un wrapper `tui.js` que re-exporta `dist/tui.js`):

```json
{
  "$schema": "https://opencode.ai/v2/cli.json",
  "plugins": ["/tmp/subagent-monitor-dev"]
}
```

Puntos a verificar:

- el JSON es válido;
- el archivo es `~/.config/opencode/cli.json` (en OpenCode 2, las entradas en `tui.json` no se usan);
- el campo se llama `plugins` (en plural);
- no lo registraste con `opencode plugin add` (ese comando lo agrega como plugin de servidor en `opencode.json`);
- para build local, ejecutaste `pnpm build` y `/tmp/subagent-monitor-dev/tui.js` re-exporta la ruta absoluta a `dist/tui.js`;
- reiniciaste OpenCode después de cambiar config;
- si seguís en OpenCode 1, fijá `opencode-subagent-statusline@1.3.1` bajo `"plugin"` en `~/.config/opencode/tui.json` (`2.x` no carga en OpenCode 1).

### 2. Revisá logs de OpenCode

```sh
grep -n "subagent-statusline\|failed to load tui plugin" ~/.local/share/opencode/log/*.log
```

Buscá errores de:

- paquete no encontrado;
- ruta inválida;
- entrypoint incorrecto;
- dependencia peer no disponible;
- excepción al inicializar la TUI.

## OpenCode sigue usando una versión vieja

OpenCode puede cachear paquetes.

Probá limpiar:

```txt
~/.cache/opencode/packages/
```

Después reiniciá OpenCode.

Si estás probando localmente, asegurate de que `cli.json` apunte a tu directorio local de desarrollo (cuyo `tui.js` re-exporta `dist/tui.js`), no al paquete npm cacheado.

## No veo subagentes aunque están corriendo

Posibles causas:

1. OpenCode no emitió todavía un evento que el plugin pueda interpretar.
2. La actividad pertenece a otra sesión.
3. La fila existe pero fue colapsada con otra representación.
4. La sesión todavía no tiene `targetSessionID` navegable.
5. El plugin no cargó correctamente.

Qué revisar:

- logs de OpenCode;
- si la sidebar está habilitada;
- si la sección está colapsada;
- si la actividad pertenece a la sesión actual;
- si `<leader>z` (o `Alt+B` en legacy 1.x) enfoca la lista;
- si el problema se reproduce con una nueva delegación.

Para debug profundo, activá eventos:

```sh
OPENCODE_SUBAGENT_STATUSLINE_DEBUG_EVENTS=1 opencode
```

## Veo menos filas de las esperadas

Puede ser correcto.

En OpenCode 2 (`src/v2/`) no se deduplica nada, pero las filas completadas (`done` y `unknown`) se limitan a `3` mientras `showCompleted` es `false` (presiona `c` con foco o ejecuta `Subagents: Toggle completed history` para mostrar todas las hijas de la sesión). En OpenCode 1 / `./runtime` legacy, el plugin además deduplica representaciones técnicas del mismo trabajo:

Ejemplo interno:

```txt
tool:prt_task
subtask:prt_1
ses_child
```

Fila visible:

```txt
Review current diff
```

Esto evita mostrar wrappers `task`/`delegate` como subagentes duplicados.

Si querés entender la regla, leé:

- [Modelo de estado y contadores](./05-modelo-de-estado-y-contadores.md)
- [Renderizado y deduplicación](./06-renderizado-y-deduplicacion.md)

## El total no coincide con la cantidad de filas

También puede ser correcto.

`Σ total` cuenta ejecuciones reales, no filas visibles.

Casos normales:

| Caso                                            | Por qué pasa                                 |
| ----------------------------------------------- | -------------------------------------------- |
| Hay más entradas internas que filas             | El render colapsó duplicados.                |
| El total es mayor que filas visibles            | Filas `done` viejas se ocultaron o podaron.  |
| Un wrapper aparece pero no suma                 | `source: "tool"` es evidencia, no ejecución. |
| Un subtask y una sesión cuentan una sola vez    | El contador se reconcilió hacia la sesión real. |

## Veo subagentes `running` viejos

El plugin es conservador para cerrar filas viejas.

No marca un subagente como `done` solo porque pasó tiempo. Primero busca evidencia en:

- estado vivo de TUI;
- estado de sesión de OpenCode;
- mensajes del child;
- actividad reciente del parent;
- umbral de stale-running.

Si una fila queda `running`, puede ser porque no hubo evidencia terminal segura.

Para diagnóstico, se puede ajustar temporalmente:

```sh
OPENCODE_SUBAGENT_STATUSLINE_STALE_RUNNING_MS=3600000 opencode
```

No uses valores muy bajos como configuración permanente salvo que entiendas el riesgo: podrías cerrar visualmente trabajo que sigue activo.

## No aparecen tokens/contexto

Esto es común.

El plugin muestra tokens/contexto solo si encuentra datos en alguna fuente:

- eventos de OpenCode;
- estado vivo de TUI;
- SQLite de OpenCode;
- logs recientes.

Si OpenCode no expone esa información o el formato cambió, la fila se muestra sin tokens.

Podés probar una ruta custom a la DB:

```sh
OPENCODE_SUBAGENT_STATUSLINE_OPENCODE_DB=/path/to/opencode.db opencode
```

Pero la ausencia de tokens no significa necesariamente que el plugin esté roto.

## `Alt+B` no enfoca la lista

En el plugin 2.x el atajo es `<leader>z`, no `Alt+B`: OpenCode 2 usa `Alt+B` para navegar por palabras en el prompt (`Option+Left` en macOS). Las verificaciones siguientes aplican a la línea legacy 1.x y, con `<leader>z`, a 2.x.

Verificá:

1. que el plugin cargó;
2. que la sidebar está habilitada;
3. que hay filas visibles o la sección existe;
4. que OpenCode no está capturando el atajo en otra capa;
5. que la versión de OpenCode expone la API de keymap esperada o la fallback legacy.

También podés probar desde la command palette:

```txt
Toggle subagent list focus
```

(En legacy 1.x: `Subagents: Focus sidebar list`.)

Si el comando funciona pero el atajo no, el problema probablemente está en keybinding/capa de foco.

## `Enter` no abre una sesión

Una fila solo puede abrirse si tiene una sesión real navegable.

Condición típica:

```txt
targetSessionID = "ses_..."
```

Si la fila viene de:

- `tool:*` sin target;
- `subtask:*` sin sesión real;
- evidencia incompleta;

entonces puede mostrarse pero no navegar.

Esto es intencional. La UI no inventa una sesión de destino.

## La sección desaparece o se colapsa

En el plugin 2.x las preferencias de UI se guardan con `context.storage` de OpenCode (en legacy 1.x se usaba `api.kv` con `subagents.sidebar.expanded` y `subagents.sidebar.enabled`).

Probá:

- usar `Subagents: Toggle monitor` (en legacy 1.x: `Subagents: Toggle sidebar section`);
- usar `<leader>z` (en legacy 1.x: `Alt+B`);
- reiniciar OpenCode;
- revisar si el problema aparece solo en una sesión o globalmente.

## Build local no refleja cambios

Pasos:

1. Corré build:

   ```sh
   pnpm build
   ```

2. Verificá que `~/.config/opencode/cli.json` apunte a tu directorio local de desarrollo (por ejemplo `/tmp/subagent-monitor-dev`) y que su `tui.js` re-exporte:

   ```txt
   /absolute/path/to/sub-agent-statusline/dist/tui.js
   ```

3. Reiniciá OpenCode.
4. Si seguís viendo el paquete npm, revisá cache de OpenCode.

## Tests fallan por estado o filesystem

Los tests de runtime usan temp dirs y variables de entorno.

Si agregaste una variable nueva que se muta en tests, asegurate de restaurarla en `test/setup.ts`.

Si un test escribe archivos:

- usá `createRuntimeHarness()`;
- no hardcodees rutas globales;
- limpiá timers/mocks;
- preferí fixtures chicos.

## Tests con tiempo fallan de forma intermitente

Usá fake timers explícitos.

Helper recomendado:

```ts
useFrozenTime("2026-01-01T00:00:00.000Z");
```

Evitá depender del reloj real si estás probando duración, poda o stale-running.

## Snapshots frágiles

Si un snapshot falla por cambios menores de formato, preguntate si realmente querés proteger todo el output.

Preferí asserts focalizados:

```ts
expect(output).toContain("1 running");
expect(output).toContain("Review current diff");
```

Usá snapshot solo si el shape completo es el contrato.

## `pnpm typecheck` pasa pero el paquete puede no publicar bien

Si tocaste packaging, exports, assets o `package.json.files`, corré:

```sh
pnpm build
pnpm pack --dry-run
```

## Docs en `docs/es/` no aparecen en npm

Con la configuración actual de `package.json`, se publican:

```txt
dist
assets
README.md
```

`docs/es/` es documentación del repo, pero no se incluiría en el paquete npm.

Si se quiere publicar, hay que agregar `docs` o `docs/es` a `package.json.files` y validar con:

```sh
pnpm pack --dry-run
```

## Activar log de eventos

Para investigar eventos reales:

```sh
OPENCODE_SUBAGENT_STATUSLINE_DEBUG_EVENTS=1 opencode
```

El log se escribe como JSONL bajo runtime/tmp, por ejemplo:

```txt
$XDG_RUNTIME_DIR/opencode-subagent-statusline/tui-events.log
```

Precaución: puede crecer rápido y contener datos de sesiones.

## Checklist rápido

Cuando algo falla, seguí este orden:

1. ¿OpenCode carga el plugin?
2. ¿`cli.json` (o `tui.json` con `@1.3.1` en OpenCode 1) apunta al paquete o directorio local correcto?
3. ¿Reiniciaste OpenCode?
4. ¿Hay errores en logs?
5. ¿Estás viendo una versión cacheada?
6. ¿La sidebar está habilitada y expandida?
7. ¿Hay eventos reales de subagentes?
8. ¿El item tiene `targetSessionID` si esperás navegación?
9. ¿La ausencia de tokens/contexto puede ser normal?
10. ¿El comportamiento puede ser deduplicación correcta?

## Archivos útiles para investigar

| Archivo                               | Cuándo mirarlo                                |
| ------------------------------------- | --------------------------------------------- |
| `README.md`                           | Instalación y troubleshooting básico.         |
| `docs/es/02-instalacion-y-uso.md`     | Uso normal y setup local.                     |
| `docs/es/08-configuracion-avanzada.md`| Variables de entorno, rutas y debug.          |
| `src/events.ts`                       | Si un evento no se interpreta.                |
| `src/state.ts`                        | Si el conteo o persistencia parece incorrecto.|
| `src/render.ts`                       | Si una fila aparece/desaparece raro.          |
| `src/v2/reconcile.ts`                 | Si un `running` viejo no se cierra o falla al reanudar. |
| `src/v2/tui.tsx`                      | Si falla UI, keymaps, slots o navegación.     |
| `test/helpers/runtime-harness.ts`     | Si fallan tests de filesystem/env.            |
