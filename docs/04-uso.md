# 04 · Uso

## Índice

- [Script de tema Plasma (`arch-plasma-x11-win11os.sh`)](#script-de-tema-plasma-arch-plasma-x11-win11ossh)
  - [Ejecución básica](#ejecución-básica)
  - [Opción `--icons`](#opción---icons)
  - [Salida esperada](#salida-esperada)
  - [Pasos posteriores en el escritorio](#pasos-posteriores-en-el-escritorio)
- [Rotación de IP con OpenVPN](#rotación-de-ip-con-openvpn)
  - [Uso manual (`vpnreset`)](#uso-manual-vpnreset)
  - [Uso automático (timer cada 15 minutos)](#uso-automático-timer-cada-15-minutos)
  - [Comprobaciones y logs](#comprobaciones-y-logs)
  - [Desactivar la rotación automática](#desactivar-la-rotación-automática)
- [Notas y limitaciones](#notas-y-limitaciones)

---

## Script de tema Plasma (`arch-plasma-x11-win11os.sh`)

### Ejecución básica

Desde la raíz del repositorio (recuerda las comillas: la ruta tiene espacios):

```bash
bash "themes/Plasma X11/arch-plasma-x11-win11os.sh"
```

El script se encarga de todo en un solo paso: actualizar el sistema, instalar Plasma (X11), configurar el display manager, instalar la integración VMware, descargar e instalar el tema Win11OS y aplicarlo, reiniciar la shell de Plasma y limpiar los temporales.

> Es **idempotente en lo esencial**: usa `pacman -S --needed`, de modo que relanzarlo no reinstala lo que ya existe; simplemente re-aplica el tema.

### Opción `--icons`

Añade el paquete de **iconos Win11** del mismo autor:

```bash
bash "themes/Plasma X11/arch-plasma-x11-win11os.sh" --icons
```

Efectos adicionais:

1. Clona `https://github.com/yeyushengfan258/Win11-icon-theme.git` (shallow, `--depth=1`).
2. Ejecuta su `install.sh -d "$HOME/.local/share/icons"` (instalación a nivel de usuario).
3. Registra el tema de iconos en `~/.config/kdeglobals` (`[Icons] Theme=…`) buscando un directorio cuyo nombre contenga `Win11`.

### Salida esperada

El script imprime el progreso con el prefijo `==>`:

```text
==> Actualizando sistema
==> Instalando Plasma mínimo (sin metapaquete pesado)
==> Añadiendo sesión X11 para Plasma 6
==> Instalando y habilitando SDDM (si no usas LightDM)
==> Integración VMware (clipboard, drag&drop)
==> Descargando Win11OS-kde (Global Theme + piezas)
==> Ejecutando instalador oficial del tema
==> Intentando aplicar el Look-and-Feel Win11OS (si está registrado)
   Aplicado Look-and-Feel: <id>        ← o el aviso de fallback por componentes
==> Reiniciando shell/ventanas para ver cambios al instante

✅ Listo.
…(instrucciones finales: elegir sesión Plasma (X11), ajuste manual del tema, --icons)
```

Si detecta LightDM habilitado, en su lugar verás: `==> Detectado LightDM habilitado; no se tocará SDDM`.

### Pasos posteriores en el escritorio

1. **Cierra sesión** y en la pantalla de login elige **«Plasma (X11)»**.
2. Si aún ves el tema Breeze: *Preferencias → Apariencia → Global Theme* → busca «Win11OS / We10XOS / Win11»; o aplica manualmente los estilos *Plasma Style* y *Colors* que empiezan por Win11/We10X.
3. Para los iconos: ejecuta el script con `--icons` (ver arriba).

## Rotación de IP con OpenVPN

Requiere haber completado la [instalación](03-instalacion.md#instalación-de-la-rotación-automática-de-ip-openvpn) (script `vpnreset` + servicio + timer).

### Uso manual (`vpnreset`)

Cuando quieras renovar la IP al instante:

```bash
vpnreset
```

Secuencia que ejecuta:

1. `sudo systemctl restart openvpn-client@openvpn.service` → reinicia el túnel (pedirá la contraseña de sudo).
2. `sleep 3` → espera a que el túnel se levante.
3. Imprime la nueva IP pública:

```text
Nueva IP pública:
203.0.113.42
```

> Si `~/.local/bin` no está en tu `PATH`, ejecuta `~/.local/bin/vpnreset` o añade el directorio al PATH.

### Uso automático (timer cada 15 minutos)

Con el timer habilitado (`systemctl --user enable --now vpnreset.timer`), la rotación ocurre sola:

- Primera ejecución **2 minutos después del arranque** (`OnBootSec=2min`).
- Después, **cada 15 minutos** desde la última activación (`OnUnitActiveSec=15min`).
- `Persistent=true`: si el equipo estuvo apagado cuando tocaba una ejecución, se repondrá.

No hay que hacer nada más; el script muestra la IP en el *journal* de usuario (no en la terminal).

### Comprobaciones y logs

```bash
# ¿El timer está activo? Muestra la próxima ejecución planificada
systemctl --user list-timers | grep vpnreset

# Últimas ejecuciones del servicio (salida de vpnreset, incluida la IP)
journalctl --user -u vpnreset.service -n 20 --no-pager

# Estado detallado de la última ejecución
systemctl --user status vpnreset.service
```

Salida típica de `list-timers`:

```text
NEXT                         LEFT     LAST                         PASSED  UNIT              ACTIVATES
Mon 2026-12-28 10:15:00 CET 12min left Mon 2026-12-28 10:00:01 CET 3min ago vpnreset.timer  vpnreset.service
```

### Desactivar la rotación automática

```bash
systemctl --user disable --now vpnreset.timer
```

Con esto se detiene la programación; el comando manual `vpnreset` sigue disponible. Para eliminar por completo la instalación, borra los tres ficheros:

```bash
rm ~/.local/bin/vpnreset \
   ~/.config/systemd/user/vpnreset.service \
   ~/.config/systemd/user/vpnreset.timer
systemctl --user daemon-reload
```

## Notas y limitaciones

- **El script Plasma modifica el sistema**: hace `pacman -Syu` (actualización total) y habilita servicios de sistema (`sddm`, `vmtoolsd`, `vmware-vmblock-fuse`). Ejecútalo en máquinas desechables/VMs o cuando asumas esos cambios.
- **Requiere conexión a GitHub** para descargar los temas; sin red, la fase del tema fallará (el instalador del tema está protegido con `|| true`, pero el `git clone` no).
- **La rotación VPN depende de la unidad `openvpn-client@openvpn.service`**: si tu instancia se llama distinto, ajusta el script `vpnreset` (ver [05-configuracion](05-configuracion.md)).
- **El timer es de usuario**: se gestiona con `systemctl --user` y solo actúa mientras la sesión de usuario está activa (no es un timer de sistema).
- La IP mostrada (`curl -s ifconfig.me`) es la IP de **salida a Internet**; con el túnel activo coincide con la IP del servidor VPN.