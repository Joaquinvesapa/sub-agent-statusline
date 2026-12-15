# Instalación y uso

`opencode-subagent-statusline` se instala como plugin TUI de OpenCode. Una vez activo, agrega una sección de subagentes en la sidebar y un resumen compacto en la pantalla de inicio cuando hay actividad.

## Instalación rápida

El plugin `2.x` soporta **únicamente OpenCode 2**. Agregá el paquete al array `plugins` en `~/.config/opencode/cli.json`:

```json
{
  "$schema": "https://opencode.ai/v2/cli.json",
  "plugins": ["opencode-subagent-statusline"]
}
```

La ruta usual es:

```txt
~/.config/opencode/cli.json
```

Después reiniciá OpenCode.

> **Nota para OpenCode 2:** Los plugins de terminal se configuran en `cli.json` usando el array plural `plugins`; las entradas en `tui.json` no se usan en OpenCode 2. No lo instales con `opencode plugin add`, porque ese comando también registra el paquete como plugin de servidor en `opencode.json`.
>
> **OpenCode 1 (legacy):** El plugin `2.x` no carga en OpenCode 1. Si seguís en OpenCode 1, fijá `opencode-subagent-statusline@1.3.1` (o `@legacy`) bajo `"plugin"` en `~/.config/opencode/tui.json`.

## Qué deberías ver

Cuando haya actividad de subagentes, el plugin puede mostrar:

- subagentes corriendo;
- subagentes terminados recientemente;
- subagentes con error;
- duración;
- uso de tokens/contexto cuando OpenCode lo expone;
- un resumen agregado en home;
- una lista navegable en la sidebar.

Ejemplo conceptual:

```txt
Subagentes
  ● Review current diff       00:42
  ✓ Run tests                 01:10
  ✕ Typecheck                 00:08

▸ 1 running · 1 done · 1 error · Σ 3 total
```

Los textos exactos pueden variar según el estado, la versión de OpenCode y la información disponible en eventos.

## Probar una build local

Para desarrollar o probar cambios locales en OpenCode 2, compilá el plugin y creá un directorio con un archivo `tui.js` que re-exporte la build (OpenCode 2 resuelve `<directorio>/tui`):

```sh
pnpm install --ignore-scripts
pnpm build
mkdir -p /tmp/subagent-monitor-dev
echo 'export { default } from "/absolute/path/to/sub-agent-statusline/dist/tui.js";' \
  > /tmp/subagent-monitor-dev/tui.js
```

Después agregá ese directorio a `~/.config/opencode/cli.json`:

```json
{
  "$schema": "https://opencode.ai/v2/cli.json",
  "plugins": ["/tmp/subagent-monitor-dev"]
}
```

Usá una ruta absoluta. No copies solamente `dist/tui.js` a otro lugar sin entender las dependencias: el plugin espera correr dentro del contexto del paquete/proyecto o del cache de OpenCode.

## Uso diario

El plugin no requiere comandos para empezar a recolectar actividad. Una vez cargado:

1. OpenCode emite eventos de sesiones, mensajes y partes.
2. El plugin detecta actividad de subagentes.
3. La sidebar muestra filas relevantes.
4. El resumen inferior aparece cuando hay actividad o conteo.
5. Si una fila tiene una sesión real asociada, se puede abrir desde la UI.

## Estados visibles

| Estado    | Qué significa                                               |
| --------- | ----------------------------------------------------------- |
| `running` | Hay evidencia de trabajo activo, pendiente o en progreso. |
| `done`    | El trabajo terminó o quedó idle exitosamente.             |
| `error`   | Hubo error, fallo, cancelación o aborto.                  |

OpenCode puede emitir muchas palabras distintas para estados. El plugin las normaliza a estos tres estados internos.

## Total ejecutado

El total mostrado como `Σ total` no es una suma de filas visibles.

Representa ejecuciones reales de subagentes.

Por eso estas situaciones son normales:

| Situación                                                 | Resultado correcto                  |
| --------------------------------------------------------- | ----------------------------------- |
| Un wrapper `task` y una sesión real representan lo mismo | Cuenta 1.                           |
| Hay tres entradas internas pero una sola fila visible    | Puede contar 1.                     |
| Un `done` viejo ya no se ve                              | El total histórico no baja.        |
| Tokens/contexto no aparecen                              | La fila se muestra sin esos datos. |

Para más detalle, ver [Modelo de estado y contadores](./05-modelo-de-estado-y-contadores.md).

## Navegación básica

En el plugin 2.x (OpenCode 2), presioná `<leader>z` (tu leader configurado en OpenCode, `ctrl+x` por defecto, seguido de `z`) o ejecutá `Toggle subagent list focus` desde la paleta de comandos. Las teclas de la lista son `j`/`k`, `Enter`, `h`/`l`, `c` y `Esc`; ver [Interfaz TUI](./07-interfaz-tui.md#navegación-por-teclado-en-opencode-2). La tabla siguiente describe la línea legacy 1.x (rama `v1`).

La sidebar soporta navegación por teclado cuando la lista está enfocada.

| Atajo              | Acción                                                      |
| ------------------ | ----------------------------------------------------------- |
| `Alt+B`            | Alterna foco entre la lista de subagentes y el prompt.    |
| `j` / `ArrowDown`  | Mueve la selección al siguiente subagente visible.        |
| `k` / `ArrowUp`    | Mueve la selección al subagente anterior.                 |
| `Enter`            | Abre la sesión seleccionada, si hay una sesión navegable. |
| `c`                | Alterna completed history para filas `done` retenidas.    |
| `h` / `ArrowLeft`  | Colapsa la sección.                                       |
| `l` / `ArrowRight` | Expande la sección.                                       |
| `Esc`              | Sale del modo foco y vuelve al prompt.                    |

También podés usar la command palette de OpenCode:

```txt
Subagents: Focus sidebar list
Subagents: Toggle sidebar section
Subagents: Toggle completed history
```

## Cuándo una fila se puede abrir

Una fila se puede abrir cuando el plugin conoce un `targetSessionID` real, normalmente con forma `ses_*`.

Si la fila viene solo de un wrapper técnico o de una subtarea sin sesión conocida, puede mostrarse pero no ser navegable todavía.

## Tokens y contexto

El plugin muestra tokens/contexto solo cuando consigue evidencia confiable.

Puede obtenerla desde:

- payloads de eventos;
- estado vivo de la TUI;
- base SQLite de OpenCode;
- logs recientes.

Si OpenCode no expone esos datos, el plugin omite la información sin romper la fila.

## Problemas comunes

### El plugin no aparece

Revisá logs de OpenCode:

```sh
grep -n "subagent-statusline\|failed to load tui plugin" ~/.local/share/opencode/log/*.log
```

Después verificá:

- que `~/.config/opencode/cli.json` tenga JSON válido (en OpenCode 2 las entradas en `tui.json` no se usan);
- que el campo se llame `plugins` (en plural);
- que hayas reiniciado OpenCode;
- que si usás build local, la entrada apunte a un directorio con un `tui.js` que re-exporte `dist/tui.js` usando ruta absoluta;
- si seguís en OpenCode 1, fijá `opencode-subagent-statusline@1.3.1` bajo `plugin` en `~/.config/opencode/tui.json` (`2.x` no carga en OpenCode 1).

### Instalé una versión nueva pero veo la vieja

OpenCode puede cachear paquetes.

Probá limpiar:

```txt
~/.cache/opencode/packages/
```

Después reiniciá OpenCode.

### No veo tokens/contexto

Eso puede ser normal. La disponibilidad depende de lo que OpenCode exponga en eventos, estado, SQLite o logs.

El plugin está diseñado para seguir funcionando aunque esa información falte.

## Siguiente lectura

Para entender cómo se ve y navega la UI, seguí con:

- [Interfaz TUI](./07-interfaz-tui.md)

Para configuración avanzada, debug y rutas:

- [Configuración avanzada](./08-configuracion-avanzada.md)
