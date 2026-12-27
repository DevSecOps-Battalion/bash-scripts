# 05 · Configuración

Este repositorio **no usa ficheros de configuración ni variables de entorno**: todos los ajustes viven dentro de los scripts/guías o en las units systemd que estas generan. Este fichero inventaría los puntos configurables reales, dónde están y cómo cambiarlos.

## Índice

- [Configuración del script de tema Plasma](#configuración-del-script-de-tema-plasma)
  - [Argumentos de línea de comandos](#argumentos-de-línea-de-comandos)
  - [Valores fijos (hardcodeados)](#valores-fijos-hardcodeados)
  - [Patrones de detección del tema](#patrones-de-detección-del-tema)
- [Configuración de la rotación OpenVPN](#configuración-de-la-rotación-openvpn)
  - [Parámetros del timer (`vpnreset.timer`)](#parámetros-del-timer-vpnresettimer)
  - [Parámetros del script (`vpnreset`)](#parámetros-del-script-vpnreset)
  - [Cambiar el intervalo de rotación](#cambiar-el-intervalo-de-rotación)
- [Ajustes del repositorio](#ajustes-del-repositorio)
- [Lo que NO es configurable](#lo-que-no-es-configurable)

---

## Configuración del script de tema Plasma

### Argumentos de línea de comandos

El script [`arch-plasma-x11-win11os.sh`](../themes/Plasma%20X11/arch-plasma-x11-win11os.sh) acepta **un único argumento**:

| Argumento | Efecto |
|---|---|
| `--icons` | Instala además el tema de iconos Win11 (`Win11-icon-theme`) en `~/.local/share/icons` y lo registra como tema de iconos en `kdeglobals`. |

Cualquier otro argumento se ignora (el script solo comprueba `[[ "${1:-}" == "--icons" ]]`).

### Valores fijos (hardcodeados)

Todo lo demás está fijado en el cuerpo del script. Si necesitas comportamientos distintos, edita el fichero:

| Valor | Dónde | Valor actual |
|---|---|---|
| Actualización del sistema | `pacman -Syu --noconfirm` | Sí, sin confirmación |
| Packages de Plasma | línea de `pacman -S` | `plasma-desktop dolphin konsole kde-gtk-config` |
| Packages de sesión X11 | línea de `pacman -S` | `plasma-x11-session kwin-x11` |
| Display manager alternativo | bloque `if systemctl is-enabled lightdm…` | SDDM (se omite si LightDM está habilitado) |
| Packages VMware | línea de `pacman -S` | `open-vm-tools gtkmm3` |
| Servicios VMware habilitados | `systemctl enable --now …` | `vmtoolsd.service`, `vmware-vmblock-fuse.service` |
| Repo del tema global | `git clone --depth=1 …` | `https://github.com/yeyushengfan258/Win11OS-kde.git` |
| Repo de iconos (con `--icons`) | `git clone --depth=1 …` | `https://github.com/yeyushengfan258/Win11-icon-theme.git` |
| Directorio de instalación del tema | `install.sh` del repo externo | `~/.local/share` (nivel usuario) |
| Estilo de widgets Qt | `kwriteconfig6 --file kdeglobals …` | `widgetStyle=kvantum` |
| Fallback de tema Kvantum | `printf … kvantum.kvconfig` | `Win11OS` (si no se detecta ninguno) |
| Reinicio de shell | final del script | `plasmashell --replace` + `kwin_x11 --replace` |

### Patrones de detección del tema

El script busca los componentes instalados con expresiones `grep -i -E`:

| Búsqueda | Patrón | Directorios consultados |
|---|---|---|
| Look-and-Feel | `win11\|we10x` | salida de `lookandfeeltool -l` |
| Tema de escritorio | `win11\|we10x` | `~/.local/share/plasma/desktoptheme` |
| Esquema de colores | `win11\|we10x` | `~/.local/share/color-schemes` |
| Tema Kvantum | `win11\|we10x` | `~/.local/share/Kvantum` |
| Decoración Aurorae | `win11\|we10x` | `~/.local/share/aurorae` (se antepone el prefijo `__aurorae__`) |
| Tema de iconos (`--icons`) | `Win11` | `~/.local/share/icons` |

Para usar otro tema compatible (p. ej. un fork), cambia esos patrones en el script.

## Configuración de la rotación OpenVPN

Los parámetros viven en los tres ficheros que crea la guía [`OpenVPN/arch-linux-vpn-self-restart.md`](../OpenVPN/arch-linux-vpn-self-restart.md).

### Parámetros del timer (`vpnreset.timer`)

| Clave | Valor | Significado | Cómo cambiarlo |
|---|---|---|---|
| `OnBootSec` | `2min` | Primer disparo 2 minutos después del arranque | Edita `~/.config/systemd/user/vpnreset.timer` |
| `OnUnitActiveSec` | `15min` | Repite cada 15 min desde la última activación | Idem |
| `Persistent` | `true` | Repone ejecuciones perdida si el equipo estaba apagado | Ponlo a `false` para no reponer |
| `WantedBy` | `timers.target` | Se activa al habilitar el timer | No tocar |

Tras editar el timer: `systemctl --user daemon-reload && systemctl --user restart vpnreset.timer`.

### Parámetros del script (`vpnreset`)

| Elemento | Valor actual | Cómo cambiarlo |
|---|---|---|
| Unidad OpenVPN reiniciada | `openvpn-client@openvpn.service` (instancia `openvpn`) | Edita `~/.local/bin/vpnreset` y sustituye el nombre de la instancia |
| Espera tras el reinicio | `sleep 3` segundos | Auméntalo si el túnel tarda más en levantar |
| Servicio de consulta de IP | `curl -s ifconfig.me` | Cámbialo por otro endpoint (p. ej. `ifconfig.co`, `api.ipify.org`) |

### Cambiar el intervalo de rotación

Ejemplo: rotar cada **5 minutos** en lugar de 15:

```bash
# Editar el timer
sed -i 's/OnUnitActiveSec=15min/OnUnitActiveSec=5min/' ~/.config/systemd/user/vpnreset.timer
systemctl --user daemon-reload
systemctl --user restart vpnreset.timer
systemctl --user list-timers | grep vpnreset   # comprobar
```

> Nota: rotar con demasiada frecuencia puede hacer que el proveedor VPN te limite o marque la cuenta; 15 minutos es el valor por defecto de la guía.

## Ajustes del repositorio

| Fichero | Ajuste | Detalle |
|---|---|---|
| `.gitattributes` | `* text=auto` | Git normaliza los finales de línea de los ficheros de texto (LF en el repositorio). No hay reglas de diff/merge personalizadas |

No hay más configuración: ni `.editorconfig`, ni hooks, ni CI, ni `package.json`/manifiestos similares.

## Lo que NO es configurable

Para fijar expectativas:

- **No hay variables de entorno** leídas por ninguno de los artefactos.
- **No hay ficheros `.env`, `.conf` ni opciones de línea de comandos** además del `--icons` del script Plasma.
- Los nombres de las units systemd (`vpnreset.*`) son fijos en la guía; si renombra el servicio, renómbralo también en `vpnreset.service`/`.timer` y en los comandos de verificación.
- La guía de VPN **no** configura OpenVPN en sí (servidor, credenciales, `.ovpn`): eso corresponde a la unidad `openvpn-client@openvpn.service` que debe existir previamente en el sistema.