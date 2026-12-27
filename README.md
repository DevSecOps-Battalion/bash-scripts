# bash-scripts

Colección de **scripts Bash y guías operativas** de la organización [DevSecOps-Battalion](https://github.com/DevSecOps-Battalion): aprovisionamiento de escritorios Linux con estética Windows 11 y automatización de la renovación de IP mediante OpenVPN.

## Características destacadas

- 🖥️ **`themes/Plasma X11/arch-plasma-x11-win11os.sh`** — instala Arch Linux + KDE Plasma 6 (X11) con el tema global **Win11OS** (yeyushengfan258), integración **VMware** (portapapeles, drag & drop), display manager con detección de LightDM/SDDM y opción `--icons` para el paquete de iconos Win11. Todo se instala a nivel de usuario (`~/.local/share`), sin ensuciar el sistema.
- 🔄 **`OpenVPN/arch-linux-vpn-self-restart.md`** — procedimiento completo para **rotar la IP pública cada 15 minutos**: script `vpnreset` + servicio y timer systemd de usuario que reinician `openvpn-client@openvpn.service` y muestran la nueva IP. También usable manualmente con un solo comando.
- 📦 Sin dependencias de gestores de paquetes: solo `pacman`, `systemd`, `git` y `curl`.

## Stack

Bash · Arch Linux · pacman · KDE Plasma 6 (X11) · KWin · Kvantum · Aurorae · systemd (units de usuario) · OpenVPN · VMware (`open-vm-tools`) · Git

## Instalación rápida

```bash
git clone https://github.com/DevSecOps-Battalion/bash-scripts.git
cd bash-scripts
```

### Tema Plasma Win11 (Arch Linux)

```bash
bash "themes/Plasma X11/arch-plasma-x11-win11os.sh"          # básico
bash "themes/Plasma X11/arch-plasma-x11-win11os.sh" --icons  # + iconos Win11
```

Al terminar: cierra sesión y elige **«Plasma (X11)»** en el login.

### Rotación de IP con OpenVPN

Sigue la guía [`OpenVPN/arch-linux-vpn-self-restart.md`](OpenVPN/arch-linux-vpn-self-restart.md): crea `~/.local/bin/vpnreset` y las units `vpnreset.service` / `vpnreset.timer`, y actívalas con:

```bash
systemctl --user enable --now vpnreset.timer
```

Uso manual en cualquier momento: `vpnreset`.

## Documentación

| Documento | Resumen |
|---|---|
| [01 · Visión general](docs/01-vision-general.md) | Qué es el repositorio, para qué sirve, características completas de cada artefacto, stack tecnológico y límites del proyecto. |
| [02 · Arquitectura](docs/02-arquitectura.md) | Estructura de carpetas, componentes, flujo fase a fase del script Plasma y diagrama del flujo de la rotación VPN. |
| [03 · Instalación](docs/03-instalacion.md) | Requisitos previos por artefacto, clonado del repo e instalación paso a paso (script Plasma y units systemd de la VPN) con verificación. |
| [04 · Uso](docs/04-uso.md) | Cómo ejecutar cada herramienta: opciones, salida esperada, uso manual y automático de la rotación de IP, logs y desactivación. |
| [05 · Configuración](docs/05-configuracion.md) | Valores hardcodeados y dónde cambiarlos: argumentos, patrones de detección del tema, parámetros del timer y del script `vpnreset`. |

> No hay proceso de build ni despliegue: los scripts se ejecutan directamente sobre la máquina destino.

## Licencia

[MIT](LICENSE) © 2025 Rubén Santiago Yuste