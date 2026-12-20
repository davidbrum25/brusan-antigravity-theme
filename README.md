# BRUSAN · Arena & Silicio (Antigravity Theme)

Skin oscuro oficial de **BRUSAN · Desarrollo Visual** para **Antigravity App**, basado en los lineamientos canónicos de **Arena & Silicio v1.2** ([brusan.ar/marca](https://brusan.ar/marca)).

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

## Presets incluidos

- **BRUSAN · Arena & Silicio:** fondo Mineral en vetas Dorado Silíceo y Cobalto Industrial.
- **BRUSAN · Farol:** escena nocturna del farol en el muelle, fundida sin costura hacia niebla `#121110`.

Ambos presets comparten la paleta y el resaltado de sintaxis alineado al tema oficial de VS Code de BRUSAN, con contraste WCAG AA verificado en todas las combinaciones.

## Superficies

- `home`: encuadre horizontal adaptado a la máscara vertical de la vista de inicio.
- `chat`: fondo atenuado para lectura prolongada sin perder textura ni carácter.
- `chatColumn`: velo horizontal arquitectónico en `#121110` con rieles de `1px` en Blanco Humo y acentos Dorado Silíceo (arriba) y Cobalto Industrial (abajo). Respeta `prefers-reduced-motion: reduce`.

## Instalación rápida

### Con Antigravity CLI (`agy`)

```bash
agy plugin install https://github.com/davidbrum25/brusan-antigravity-theme
```

### Manual con `git clone`

Linux / macOS:

```bash
git clone https://github.com/davidbrum25/brusan-antigravity-theme.git ~/.gemini/config/plugins/brusan-arena-silicio
```

Windows (PowerShell):

```powershell
git clone https://github.com/davidbrum25/brusan-antigravity-theme.git "$env:USERPROFILE\.gemini\config\plugins\brusan-arena-silicio"
```

### Activación

1. Abrí **Plugins > Installed > BRUSAN · Arena & Silicio**.
2. Hacé clic en **Apply** en el preset que prefieras bajo **Themes**.
3. Podés cambiar de preset o volver a `Default` en cualquier momento desde **Settings > Appearance > Preset**.

## Compatibilidad

Requiere **Antigravity App `v2.42.0+`** (aplicación de escritorio local). Los plugins de tema todavía no están soportados en **Antigravity Web**.

## Licencia

Distribuido bajo licencia MIT. Ver [LICENSE](LICENSE).
