# BRUSAN · Arena & Silicio (Antigravity Theme)

Skin oscuro oficial de **BRUSAN · Desarrollo Visual** para **Antigravity App** y **Antigravity CLI**, basado en los lineamientos canónicos de **Arena & Silicio v1.2** ([brusan.ar/marca](https://brusan.ar/marca)).

El sistema es estrictamente **modo oscuro único**.

## Tokens base

| Rol | Token | Hex |
| --- | --- | --- |
| Fondo principal | Negro Grafito | `#121110` |
| Barra lateral | Superficie Elevada | `#1E1B17` |
| Tarjetas y compositor | Gris Arena Oscura | `#24201B` |
| Texto principal | Blanco Humo | `#F4F1EA` |
| Acento primario y links | Dorado Silíceo | `#D4A359` |
| Acento secundario | Cobalto Industrial | `#2589BD` |
| Código inline | Cobalto Pico | `#58C2F5` |
| Error | Error editorial | `#E8A0A0` |

## Antigravity App (escritorio `v2.42.0+`)

Incluye dos presets oscuros con la misma paleta y sintaxis alineada al tema oficial de VS Code de BRUSAN:

- **BRUSAN · Arena & Silicio:** fondo Mineral en vetas Dorado Silíceo y Cobalto Industrial.
- **BRUSAN · Farol:** escena nocturna animada del farol en el muelle anclada a la derecha (visible también en ventanas angostas), con glow dorado en dos armónicos, reflejo pulsante en el agua, bichitos de luz orbitando, lluvia suave con destellos cálidos en el cono de luz y ondas de gotas en el río.

Superficies incluidas:

- `home`: encuadre horizontal adaptado a la máscara vertical de la vista de inicio (en **Farol**, anclado arriba a la derecha para mantenerse visible en ventanas angostas).
- `chat`: fondo atenuado para lectura prolongada sin perder textura ni carácter (en **Farol**, anclado abajo a la derecha con animación atmosférica continua).
- `chatColumn`: velo horizontal arquitectónico en `#121110` con rieles de `1px` en Blanco Humo y acentos Dorado Silíceo (arriba) y Cobalto Industrial (abajo). En **Farol** usa un velo asimétrico más abierto a la derecha para dejar ver el farol en ventanas angostas. Respeta `prefers-reduced-motion: reduce`.

### Instalación en Antigravity App

Este comando instala el plugin de la **app de escritorio** (con los 2 presets y wallpapers). No agrega esquemas al selector `/theme` de la CLI porque App y CLI usan sistemas de temas separados.

```bash
agy plugin install https://github.com/davidbrum25/brusan-antigravity-theme
```

Alternativa manual con `git clone`:

Linux / macOS:

```bash
git clone https://github.com/davidbrum25/brusan-antigravity-theme.git ~/.gemini/config/plugins/brusan-arena-silicio
```

Windows (PowerShell):

```powershell
git clone https://github.com/davidbrum25/brusan-antigravity-theme.git "$env:USERPROFILE\.gemini\config\plugins\brusan-arena-silicio"
```

Activación en Antigravity App:

1. Abrí **Plugins > Installed > BRUSAN · Arena & Silicio**.
2. Hacé clic en **Apply** en el preset que prefieras bajo **Themes**.
3. Podés cambiar de preset o volver a `Default` en cualquier momento desde **Settings > Appearance > Preset**.

## Antigravity CLI (`v1.6.1+`)

Antigravity CLI carga esquemas nativos de terminal desde `~/.gemini/antigravity-cli/themes/`.

### Importación directa desde GitHub

Dentro de una sesión interactiva de `agy`:

```text
/theme import https://github.com/davidbrum25/brusan-antigravity-theme/blob/main/cli/brusan-arena-silicio.json
```

### Instalación manual

Copiá `cli/brusan-arena-silicio.json` en `~/.gemini/antigravity-cli/themes/brusan-arena-silicio.json` y seleccionalo con `/theme` (o `/theme "BRUSAN · Arena & Silicio"`). Incluye `paintScreen: true` para pintar fondo `#121110`, texto `#F4F1EA` y cursor `#D4A359`.

## Compatibilidad

- **Antigravity App `v2.42.0+`:** soportado (plugin completo con 2 presets y wallpapers).
- **Antigravity CLI `v1.6.1+`:** soportado (esquema nativo `cli/brusan-arena-silicio.json`).
- **Antigravity Web:** todavía no soporta plugins de tema.

## Licencia

Distribuido bajo licencia MIT. Ver [LICENSE](LICENSE).
