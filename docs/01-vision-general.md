# 01 · Visión general

Repositorio: **bash-scripts** · Organización: [DevSecOps-Battalion](https://github.com/DevSecOps-Battalion) · Licencia: [MIT](../LICENSE)

## Índice

- [Qué es este repositorio](#qué-es-este-repositorio)
- [Para qué sirve](#para-qué-sirve)
- [Características](#características)
  - [Script `arch-plasma-x11-win11os.sh`](#script-arch-plasma-x11-win11ossh)
  - [Guía `arch-linux-vpn-self-restart.md`](#guía-arch-linux-vpn-self-restartmd)
- [Stack tecnológico](#stack-tecnológico)
- [Licencia](#licencia)
- [Qué NO incluye este repositorio](#qué-no-incluye-este-repositorio)

---

## Qué es este repositorio

`bash-scripts` es un repositorio de **automatización y procedimientos para entornos Linux**, publicado dentro de la organización *DevSecOps-Battalion*. No es una aplicación ni un paquete instalable: es una colección pequeña y deliberada de **scripts Bash ejecutables** y **guías operativas reproducibles** que resuelven dos necesidades concretas:

1. Aprovisionar un entorno **Arch Linux + KDE Plasma (X11)** con estética *Windows 11* (tema global Win11OS de yeyushengfan258), integración con **VMware** y soporte opcional de iconos Win11.
2. Documentar e implementar la **rotación automática de la IP pública** mediante reinicios programados del cliente **OpenVPN** con un *timer* de systemd de usuario.

El repositorio está pensado para uso personal/equipo reducido: los scripts se ejecutan directamente sobre la máquina anfitriona (no hay contenedores, empaquetado ni CI).

## Para qué sirve

| Necesidad | Artefacto que la resuelve |
|---|---|
| Convertir una instalación mínima de Arch en un escritorio Plasma (X11) con apariencia Windows 11, listo para trabajar dentro de una VM VMware | [`themes/Plasma X11/arch-plasma-x11-win11os.sh`](../themes/Plasma%20X11/arch-plasma-x11-win11os.sh) |
| Renovar la IP pública de forma periódica (cada 15 min) y bajo demanda, reiniciando el túnel OpenVPN con systemd | [`OpenVPN/arch-linux-vpn-self-restart.md`](../OpenVPN/arch-linux-vpn-self-restart.md) (guía con los archivos completos) |

## Características

### Script `arch-plasma-x11-win11os.sh`

Script Bash monolítico (`set -euo pipefail`) que, en un único flujo:

- **Actualiza el sistema completo** con `pacman -Syu --noconfirm`.
- **Instala Plasma mínimo** (sin metapaquete pesado): `plasma-desktop`, `dolphin`, `konsole`, `kde-gtk-config`.
- **Añade la sesión X11** para Plasma 6: `plasma-x11-session`, `kwin-x11`.
- **Gestiona el display manager con detección inteligente**: si detecta que `lightdm.service` ya está habilitado, no toca SDDM; en caso contrario instala y habilita SDDM (`--force`, sin fallar el script si eso no es posible).
- **Configura la integración con VMware**: instala `open-vm-tools` y `gtkmm3`, y habilita `vmtoolsd.service` y `vmware-vmblock-fuse.service` (portapapeles compartido, drag & drop, montaje de carpetas).
- **Descarga e instala el tema global Win11OS-kde** (autor *yeyushengfan258*) desde GitHub en un directorio temporal (`mktemp -d`), ejecutando su `install.sh` oficial, que instala en `~/.local/share` (a nivel de usuario, sin ensuciar el sistema).
- **Aplica el tema con una estrategia de dos niveles**:
  1. Intenta aplicar el *Look-and-Feel* (LNF) registrado cuyo identificador contenga `win11` o `we10x` mediante `lookandfeeltool`.
  2. Si no existe LNF, aplica los componentes por separado: tema de escritorio Plasma, esquema de colores, **Kvantum** (estilo de widgets Qt, con `kvantum` como `widgetStyle` en `kdeglobals` y archivo `kvantum.kvconfig`) y decoración de ventanas **Aurorae** (vía `kwriteconfig6` sobre `kwinrc`).
- **Opción `--icons`**: instala además el paquete de iconos Win11 del mismo autor (`Win11-icon-theme`) en `~/.local/share/icons` y lo registra como tema de iconos en `kdeglobals`.
- **Reinicia la shell de Plasma y KWin** al final (`plasmashell --replace`, `kwin_x11 --replace`) para que los cambios se aprecien de inmediato, y limpia el directorio temporal.
- **Mensajes de progreso** (`==> …`) y una tarjeta final con los pasos posteriores (elegir la sesión *Plasma (X11)* en el login, ajuste manual del tema si hiciera falta, cómo pedir los iconos).

### Guía `arch-linux-vpn-self-restart.md`

Documento operativo (en español) que define e implementa la rotación automática de IP:

- **Script `vpnreset`** (`~/.local/bin/vpnreset`): reinicia el servicio `openvpn-client@openvpn.service`, espera 3 segundos a que levante el túnel y muestra la nueva IP pública con `curl -s ifconfig.me`.
- **Servicio systemd de usuario** (`~/.config/systemd/user/vpnreset.service`): de tipo `oneshot`, ejecuta el script anterior (`ExecStart=%h/.local/bin/vpnreset`).
- **Timer systemd de usuario** (`~/.config/systemd/user/vpnreset.timer`): se dispara 2 minutos después del arranque (`OnBootSec=2min`) y se repite cada 15 minutos (`OnUnitActiveSec=15min`), con `Persistent=true` para no perder ejecuciones si el equipo estaba apagado.
- Incluye los comandos de **habilitado** (`systemctl --user enable --now vpnreset.timer`), **verificación** (`list-timers`, `journalctl --user`), **uso manual** (`vpnreset`) y **desactivación** (`disable --now`).

## Stack tecnológico

| Capa | Tecnología |
|---|---|
| Lenguaje de los scripts | Bash (`#!/bin/bash`, `set -euo pipefail`) |
| Distribución objetivo | Arch Linux (y derivadas) |
| Gestor de paquetes | `pacman` (`-Syu`, `-S --needed --noconfirm`) |
| Entorno de escritorio | KDE Plasma 6 sobre **X11** (`plasma-desktop`, `plasma-x11-session`, `kwin-x11`) |
| Personalización | `lookandfeeltool`, `plasma-apply-desktoptheme`, `plasma-apply-colorscheme`, `kwriteconfig6`, Kvantum, Aurorae |
| Orquestación de servicios | systemd (units de **usuario** para la VPN; units de sistema para SDDM y vmtoolsd) |
| Virtualización | VMware (`open-vm-tools`, `vmtoolsd`, `vmware-vmblock-fuse`) |
| Red / VPN | OpenVPN (unidad plantilla `openvpn-client@.service`), `curl` |
| Fuentes externas de temas | Repositorios GitHub de *yeyushengfan258*: `Win11OS-kde`, `Win11-icon-theme` (clonados con `--depth=1`) |
| Control de versiones | Git (normalización LF vía `.gitattributes`) |

## Licencia

[MIT](../LICENSE) — © 2025 Rubén Santiago Yuste. Permite uso, copia, modificación y distribución sin restricción, sin garantía alguna.

## Qué NO incluye este repositorio

Para que no haya expectativas erróneas, el código actual **no** contiene:

- Manifiestos de dependencias (`package.json`, `requirements.txt`, `*.csproj`, `pom.xml`, etc.): las dependencias son paquetes de `pacman` que cada script/guía instala en tiempo de ejecución.
- Dockerfiles, CI/CD (GitHub Actions u otro), tests automatizados ni procesos de build/despliegue.
- Configuración de OpenVPN (`.ovpn`): la guía asume que **ya existe** la unidad `openvpn-client@openvpn.service` en el sistema.
- Temas ni iconos: se descargan en tiempo de ejecución desde GitHub; no se versionan aquí.
- Variables de entorno o ficheros de configuración: los valores (intervalos, nombres de servicio, URLs) están fijos en los scripts/guías; [cómo cambiarlos](05-configuracion.md).