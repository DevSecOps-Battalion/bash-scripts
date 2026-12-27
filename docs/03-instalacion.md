# 03 · Instalación

## Índice

- [Requisitos previos](#requisitos-previos)
  - [Generales](#generales)
  - [Para el script de tema Plasma](#para-el-script-de-tema-plasma)
  - [Para la rotación de IP con OpenVPN](#para-la-rotación-de-ip-con-openvpn)
- [Clonar el repositorio](#clonar-el-repositorio)
- [Instalación del script de tema Plasma](#instalación-del-script-de-tema-plasma)
- [Instalación de la rotación automática de IP (OpenVPN)](#instalación-de-la-rotación-automática-de-ip-openvpn)
- [Verificación de la instalación](#verificación-de-la-instalación)

---

## Requisitos previos

### Generales

- **Git** instalado y acceso a `https://github.com/DevSecOps-Battalion/bash-scripts.git`.
- Una shell POSIX/Bash y permisos de ejecución sobre los scripts.

### Para el script de tema Plasma

| Requisito | Detalle |
|---|---|
| Sistema | **Arch Linux** (o derivada cercana). El script usa exclusivamente `pacman` |
| Privilegios | `sudo` (el script ejecuta `sudo pacman …` y `systemctl enable` de units de sistema) |
| Red | Descarga de dos repositorios de GitHub (`Win11OS-kde` y, opcionalmente, `Win11-icon-theme`) |
| Herramientas | `pacman`, `git`, `systemctl` (systemd), `lookandfeeltool`/`plasma-apply-*`/`kwriteconfig6` (las instala el propio script junto con Plasma) |
| Recomendado | Sesión gráfica KDE posterior al script; si usas VMware, huésped con `open-vm-tools` |
| Aviso | El script **actualiza todo el sistema** (`pacman -Syu`) y puede pedir reinicio de sesión al terminar |

### Para la rotación de IP con OpenVPN

| Requisito | Detalle |
|---|---|
| Sistema | Linux con **systemd de usuario** (`systemctl --user`) |
| OpenVPN | Cliente instalado y una unidad **`openvpn-client@openvpn.service`** ya configurada y operativa (la guía **no** crea la configuración VPN, solo la reinicia) |
| Permisos | `sudo` para reiniciar la unidad de OpenVPN (lo hace el script `vpnreset`) |
| Red | `curl` disponible (para consultar `ifconfig.me`) |

## Clonar el repositorio

```bash
git clone https://github.com/DevSecOps-Battalion/bash-scripts.git
cd bash-scripts
```

Estructura obtenida:

```text
bash-scripts/
├── LICENSE
├── OpenVPN/arch-linux-vpn-self-restart.md
└── themes/Plasma X11/arch-plasma-x11-win11os.sh
```

> ⚠️ La ruta `themes/Plasma X11/` contiene un **espacio**: cita la ruta en la shell o escápalo (`themes/Plasma\ X11/…`).

## Instalación del script de tema Plasma

El script **no necesita instalación previa**: se ejecuta directamente y él mismo instala todo lo demás.

```bash
# Desde la raíz del repositorio
bash "themes/Plasma X11/arch-plasma-x11-win11os.sh"
```

Opciones de ejecución:

```bash
# Darlo ejecutable (opcional, si prefieres ./ en vez de bash …)
chmod +x "themes/Plasma X11/arch-plasma-x11-win11os.sh"
"themes/Plasma X11/arch-plasma-x11-win11os.sh"

# Incluye el paquete de iconos Win11
"themes/Plasma X11/arch-plasma-x11-win11os.sh" --icons
```

Qué ocurre durante la ejecución (resumen; el detalle está en [02-arquitectura](02-arquitectura.md)):

1. `sudo pacman -Syu` (actualización completa del sistema).
2. Instalación de Plasma mínimo + sesión X11 + gestión de display manager (SDDM, salvo que detecte LightDM habilitado).
3. Instalación y habilitado de `open-vm-tools` (integración VMware).
4. Descarga e instalación del tema Win11OS-kde en `~/.local/share`.
5. Aplicación del Look-and-Feel (o de sus componentes: desktop theme, colores, Kvantum, Aurorae).
6. Reinicio de `plasmashell`/`kwin_x11` y limpieza del directorio temporal.

**Después de la ejecución:** cierra sesión y, en la pantalla de login, elige la sesión **«Plasma (X11)»**. Si el tema no se aplicó solo, ajústalo a mano desde *Preferencias → Apariencia* (global theme «Win11OS / We10XOS / Win11», Plasma Style y Colors).

## Instalación de la rotación automática de IP (OpenVPN)

La guía [`OpenVPN/arch-linux-vpn-self-restart.md`](../OpenVPN/arch-linux-vpn-self-restart.md) es la fuente canónica. Resume la instalación en cuatro pasos (bloque único copiable de la guía):

```bash
# 0) Directorios necesarios
mkdir -p ~/.local/bin ~/.config/systemd/user

# 1) Script vpnreset: reinicia OpenVPN y muestra la nueva IP
cat > ~/.local/bin/vpnreset <<'EOF'
#!/bin/bash
# Reinicia OpenVPN y muestra la nueva IP pública
sudo systemctl restart openvpn-client@openvpn.service
sleep 3
echo "Nueva IP pública:"
curl -s ifconfig.me
echo
EOF
chmod +x ~/.local/bin/vpnreset

# 2) Servicio systemd de usuario
cat > ~/.config/systemd/user/vpnreset.service <<'EOF'
[Unit]
Description=Reiniciar OpenVPN y renovar IP

[Service]
Type=oneshot
ExecStart=%h/.local/bin/vpnreset
EOF

# 3) Timer: cada 15 minutos
cat > ~/.config/systemd/user/vpnreset.timer <<'EOF'
[Unit]
Description=Ejecutar vpnreset cada 15 minutos

[Timer]
OnBootSec=2min
OnUnitActiveSec=15min
Persistent=true

[Install]
WantedBy=timers.target
EOF

# 4) Recargar systemd de usuario y activar el timer
systemctl --user daemon-reload
systemctl --user enable --now vpnreset.timer
```

> Requisito previo ineludible: que exista y funcione la unidad `openvpn-client@openvpn.service` (nombre de instancia `openvpn`). Si tu unidad se llama distinto, ajusta también el nombre dentro de `~/.local/bin/vpnreset` — ver [05-configuracion](05-configuracion.md).

## Verificación de la instalación

**Rotación VPN:**

```bash
# ¿El timer está activo y con próxima ejecución planificada?
systemctl --user list-timers | grep vpnreset

# ¿El servicio terminó correctamente la última ejecución?
systemctl --user status vpnreset.service
journalctl --user -u vpnreset.service -n 20 --no-pager
```

**Script Plasma:** tras ejecutarlo, comprueba que el tema quedó instalado:

```bash
ls ~/.local/share/plasma/desktoptheme   # debe aparecer el tema Win11/We10X
lookandfeeltool -l | grep -iE 'win11|we10x'   # (solo si el instalador registró un LNF)
```

Y que los servicios de VMware están activos:

```bash
systemctl status vmtoolsd.service vmware-vmblock-fuse.service
```