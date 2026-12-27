# 02 · Arquitectura

## Índice

- [Estructura de directorios](#estructura-de-directorios)
- [Componentes](#componentes)
- [Flujo del script de tema Plasma (`arch-plasma-x11-win11os.sh`)](#flujo-del-script-de-tema-plasma-arch-plasma-x11-win11ossh)
- [Flujo de la rotación de IP con OpenVPN](#flujo-de-la-rotación-de-ip-con-openvpn)
- [Relaciones entre componentes](#relaciones-entre-componentes)
- [Convenciones del repositorio](#convenciones-del-repositorio)

---

## Estructura de directorios

```text
bash-scripts/
├── .gitattributes                          # Normalización de finales de línea (* text=auto → LF)
├── LICENSE                                # Licencia MIT (© 2025 Rubén Santiago Yuste)
├── OpenVPN/                               # Procedimientos de red/VPN
│   └── arch-linux-vpn-self-restart.md     # Guía: reinicio automático de OpenVPN cada 15 min
└── themes/                                # Temas y estética del escritorio
    └── Plasma X11/                        # Entorno KDE Plasma sobre X11
        └── arch-plasma-x11-win11os.sh     # Script: Arch + Plasma X11 + VMware + tema Win11OS
```

Dos «módulos» temáticos, uno por carpeta de primer nivel:

- **`OpenVPN/`** — todo lo relacionado con la VPN y la renovación de IP.
- **`themes/`** — organización por entorno de escritorio (`Plasma X11/`) y distribución (`arch-`).

> Nota: los nombres de las carpetas contienen espacios (`Plasma X11`); en shell hay que citarlas (`"themes/Plasma X11/…"`).

## Componentes

| Componente | Tipo | Ubicación | Rol |
|---|---|---|---|
| `arch-plasma-x11-win11os.sh` | Script Bash ejecutable | `themes/Plasma X11/` | Aprovisiona y restiliza un Arch Linux con KDE Plasma (X11) con estética Windows 11 e integración VMware |
| `arch-linux-vpn-self-restart.md` | Guía operativa (Markdown) | `OpenVPN/` | Describe e implementa la rotación automática de IP pública con `vpnreset` + timer systemd |
| `.gitattributes` | Configuración de Git | raíz | `* text=auto`: Git normaliza los finales de línea a LF al hacer commit |
| `LICENSE` | Licencia | raíz | MIT |

Artefactos **generados en tiempo de ejecución** (no versionados, creados por las guías/scripts en la máquina destino):

- `~/.local/bin/vpnreset`, `~/.config/systemd/user/vpnreset.service`, `~/.config/systemd/user/vpnreset.timer` (rotación VPN).
- Tema Win11OS en `~/.local/share/…` (desktoptheme, color-schemes, Kvantum, Aurorae), clonado temporal en `mktemp -d` y eliminado al terminar (script Plasma).

## Flujo del script de tema Plasma (`arch-plasma-x11-win11os.sh`)

El script es un pipeline lineal con `set -euo pipefail` (falla temprano ante errores). Fases en orden:

| # | Fase | Qué hace | Comandos clave |
|---|---|---|---|
| 1 | Actualizar sistema | Actualiza todo el sistema sin preguntar | `sudo pacman -Syu --noconfirm` |
| 2 | Plasma mínimo | Instala el escritorio sin metapaquete pesada | `plasma-desktop`, `dolphin`, `konsole`, `kde-gtk-config` |
| 3 | Sesión X11 | Añade la sesión X11 de Plasma 6 | `plasma-x11-session`, `kwin-x11` |
| 4 | Display manager | Si `lightdm.service` está habilitado → no toca nada; si no → instala y habilita SDDM | `systemctl is-enabled lightdm.service` / `pacman -S sddm` / `systemctl enable sddm.service --force \|\| true` |
| 5 | Integración VMware | Herramientas de VMware y sus servicios | `open-vm-tools`, `gtkmm3`; `systemctl enable --now vmtoolsd.service vmware-vmblock-fuse.service` |
| 6 | Descargar tema | Clona el tema en un directorio temporal | `mktemp -d` + `git clone --depth=1 https://github.com/yeyushengfan258/Win11OS-kde.git` |
| 7 | Instalar tema | Ejecuta el instalador oficial del tema (instala en `~/.local/share`, a nivel de usuario) | `chmod +x install.sh && ./install.sh \|\| true` |
| 8 | Aplicar tema | Estrategia de dos niveles (ver abajo) | `lookandfeeltool` / fallback por componentes |
| 9 | Iconos (opcional) | Solo con el argumento `--icons` | clona `Win11-icon-theme`, instala en `~/.local/share/icons`, registra el tema en `kdeglobals` |
| 10 | Refrescar | Reinicia shell y compositor para ver los cambios | `plasmashell --replace`, `kwin_x11 --replace` |
| 11 | Limpieza y cierre | Borra el temporal y muestra instrucciones finales | `rm -rf "$WORK"` + heredoc con pasos posteriores |

**Fase 8 en detalle (aplicación del tema):**

1. **Camino feliz:** `lookandfeeltool -l` lista los Look-and-Feel registrados; se filtra con `grep -i -E 'win11|we10x'` y se aplica el primero encontrado con `lookandfeeltool -a <id>`.
2. **Camino de respaldo** (no hay LNF registrado): aplica las piezas por separado:
   - **Tema de escritorio Plasma:** busca en `~/.local/share/plasma/desktoptheme` un nombre que contenga `win11|we10x` → `plasma-apply-desktoptheme`.
   - **Esquema de colores:** busca en `~/.local/share/color-schemes` → `plasma-apply-colorscheme` (quitando la extensión `.colors`).
   - **Kvantum:** instala `kvantum`, fuerza `widgetStyle=kvantum` en `kdeglobals` y escribe `~/.config/Kvantum/kvantum.kvconfig` con el tema detectado (fallback: `Win11OS`).
   - **Aurorae (decoración de ventanas):** busca en `~/.local/share/aurorae` y fija en `kwinrc` la clave `org.kde.kdecoration2/theme` con el prefijo `__aurorae__<tema>`.

Todos los pasos del respaldo toleran la ausencia de resultados (`|| true`, `[[ -n … ]] &&`), de modo que el script termina siempre con éxito.

## Flujo de la rotación de IP con OpenVPN

La guía define tres piezas que systemd orquesta:

```text
┌────────────────────────────┐
│ vpnreset.timer (usuario)   │  OnBootSec=2min · OnUnitActiveSec=15min · Persistent=true
└─────────────┬──────────────┘
              │ activa
              ▼
┌────────────────────────────┐
│ vpnreset.service (usuario) │  Type=oneshot
│ ExecStart=%h/.local/bin/vpnreset
└─────────────┬──────────────┘
              │ ejecuta
              ▼
┌────────────────────────────┐
│ ~/.local/bin/vpnreset      │
│ 1. sudo systemctl restart openvpn-client@openvpn.service
│ 2. sleep 3  (espera a que levante el túnel)
│ 3. curl -s ifconfig.me → muestra la nueva IP pública
└────────────────────────────┘
```

- El **timer** es el desencadenante: primero 2 minutos después del arranque y después cada 15 minutos desde la última activación; `Persistent=true` compensa periodos en los que el equipo estuvo apagado.
- El **servicio** es `oneshot` (se ejecuta una vez y termina), de **usuario** (`systemctl --user`), por lo que no necesita unidad de sistema ni root para el propio servicio; el reinicio de OpenVPN sí usa `sudo` dentro del script.
- La **unidad de OpenVPN** esperada es `openvpn-client@openvpn.service` (instancia `openvpn` de la plantilla `openvpn-client@`).
- Verificación: `systemctl --user list-timers | grep vpnreset` y `journalctl --user -u vpnreset.service -n 20 --no-pager`.
- Desactivación: `systemctl --user disable --now vpnreset.timer`.

## Relaciones entre componentes

- Los dos artefactos son **totalmente independientes**: nada del script Plasma depende de la VPN ni viceversa.
- Dependencias **externas** (descargas en tiempo de ejecución):
  - `github.com/yeyushengfan258/Win11OS-kde` → tema global (obligatoria para la parte estética del script).
  - `github.com/yeyushengfan258/Win11-icon-theme` → iconos (solo con `--icons`).
- Dependencias **del sistema**: `pacman`, `systemd`, `git`, `curl`, `awk`, `grep`; en el caso VPN, además una unidad OpenVPN ya configurada.

## Convenciones del repositorio

- `.gitattributes` con `* text=auto`: Git trata los ficheros de texto con finales de línea normalizados (LF en el repositorio), independientemente del SO desde el que se haga commit.
- Nomenclatura de ficheros: `<distribución>-<tema>.sh` / `<distribución>-<tema>.md` (p. ej. `arch-linux-vpn-self-restart`, `arch-plasma-x11-win11os`), lo que facilita filtrar por distribución.
- La documentación de uso vive dentro de `docs/` (esta carpeta); el README de la raíz es el índice.