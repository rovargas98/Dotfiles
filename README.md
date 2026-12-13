# Linux Workstation Dotfiles · Systems, Cloud & DevOps

[![OS: CachyOS](https://img.shields.io/badge/OS-CachyOS%20%C2%B7%20Arch%20Linux-00d2ff?style=flat-square&logo=archlinux&logoColor=white)](https://cachyos.org/)
[![Compositor: Hyprland](https://img.shields.io/badge/Compositor-Hyprland%20%C2%B7%20Wayland-00b4d8?style=flat-square&logo=wayland&logoColor=white)](https://hyprland.org/)
[![Multiplexer: Tmux](https://img.shields.io/badge/Terminal-Kitty%20%2B%20Tmux-1BB91F?style=flat-square&logo=tmux&logoColor=white)](Documentacion/tmux_devops_berserk.md)
[![Editor: Neovim](https://img.shields.io/badge/Editor-Neovim%20v0.11+-57A143?style=flat-square&logo=neovim&logoColor=white)](Documentacion/nvim_berserk_manga_noir.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)

Configuración versionada y modular de mi estación de trabajo **Linux** sobre **CachyOS · Arch Linux** y **Wayland**, diseñada para administración de sistemas, automatización y flujos de trabajo **Cloud & DevOps**.

El objetivo de este repositorio es disponer de una herramienta de trabajo **reproducible, rápida y centrada en teclado**: terminal desacoplada con **Tmux**, editor **Neovim** con soporte LSP para infraestructura, telemetría de sistema estable en **Waybar** y scripts de endurecimiento y mantenimiento en **Bash**.

---

## 🎯 Principios de diseño

- **Flujo centrado en terminal:** Kitty actúa como host gráfico acelerado por GPU mientras **Tmux** centraliza sesiones persistentes, pestañas, paneles y administración simultánea de servidores.
- **Estándares compatibles con producción:** Prefijo estándar `Ctrl + B` en Tmux y navegación unificada `Ctrl + H/J/K/L` con Neovim para mantener memoria muscular consistente al saltar a servidores remotos.
- **Legibilidad y telemetría estable:** Paleta oscura de alto contraste con tipografía `JetBrainsMono Nerd Font` y números tabulares `tnum` para evitar desplazamientos visuales en la barra de estado.
- **Automatización repetible:** Scripts de red, cortafuegos UFW, servicios systemd y despliegue mediante enlaces simbólicos.

---

## 🧩 Arquitectura del entorno

### 1. Terminal desacoplada · Kitty + Tmux
Documentación técnica en [tmux_devops_berserk.md](Documentacion/tmux_devops_berserk.md) y [kitty_completo.md](Documentacion/kitty_completo.md).
- **Kitty en Wayland:** Aceleración por GPU y baja latencia como capa de renderizado.
- **Tmux como plano de control:** Auto-attach limpio a la sesión principal, persistencia automática tras reinicios con `tmux-resurrect` y `tmux-continuum`, y modo **Broadcast con `F11`** mediante `synchronize-panes` para ejecutar comandos en varios nodos a la vez.
- **Integración bidireccional con Neovim:** Navegación transparente entre paneles de Tmux y buffers de Neovim usando `vim-tmux-navigator`.

### 2. Neovim orientado a infraestructura y DevOps
Documentación técnica en [nvim_berserk_manga_noir.md](Documentacion/nvim_berserk_manga_noir.md).
- Gestión modular de plugins con `lazy.nvim` y resaltado sintáctico con **Treesitter**.
- Aprovisionamiento autónomo de servidores de lenguaje mediante **Mason**:
  - `bash-language-server` · scripts de administración y automatización.
  - `dockerfile-language-server` · definición de contenedores.
  - `yaml-language-server` · manifiestos de infraestructura y CI/CD.
  - `ansible-language-server` · playbooks y roles de configuración.
  - `pyright` · scripting y utilidades en Python.

### 3. Gestor de ventanas y telemetría · Hyprland + Waybar + Eww
Documentación técnica en [waybar_berserk_cyberpunk.md](Documentacion/waybar_berserk_cyberpunk.md) y [eww_documentacion_completa.md](Documentacion/eww_documentacion_completa.md).
- **Hyprland:** Reglas de mosaico, configuración modular en Lua, bloqueador `hyprlock`, lanzador `rofi`, notificaciones `mako` y *scratchpads* rápidos con `pyprland`.
- **Waybar sin jitter:** Telemetría de CPU y GPU con formato numérico fijo de dos dígitos y métricas de red movidas a *tooltips* interactivos para mantener la barra estática.
- **Panel de control Eww:** Widget lateral en CSS nativo para audio, recursos de sistema y filtro de luz nocturna.

---

## 🛠️ Scripts de sistemas y seguridad · `scripts-SYS/`

| Script | Propósito | Privilegios |
| :--- | :--- | :--- |
| `secure-docker-ufw.sh` | Endurecimiento de reglas UFW para evitar la exposición involuntaria de puertos publicados por Docker. | `sudo` |
| `configurador-firewall.sh` | Detección de puertos libres y generación de reglas UFW restringidas por interfaz y subred local. | `sudo` |
| `fix-nvidia-power.sh` | Configuración de servicios systemd de NVIDIA para preservar estado de VRAM en suspensión y regeneración de `initramfs`. | `sudo` |
| `fix-sddm.sh` | Resolución de incidencias de pantalla negra y bloqueo de sesión en SDDM sobre Wayland. | `sudo` |
| `setup-portals.sh` | Configuración de portales XDG para captura de pantalla y compartición de ventanas en Wayland. | Usuario |
| `enable-phone-connect.sh` | Apertura acotada en UFW y activación de servicios locales para sincronización con dispositivos móviles. | `sudo` |

---

## ⌨️ Atajos principales

| Atajo | Acción |
| :--- | :--- |
| `SUPER + Return` | Abrir terminal principal con Kitty y Tmux |
| `SUPER + R` | Lanzador de aplicaciones Rofi |
| `SUPER + I` | Visor interactivo de atajos de teclado |
| `SUPER + E` | Explorador de archivos en terminal Yazi |
| `SUPER + A` | Mostrar u ocultar panel lateral Eww |
| `SUPER + [H/J/K/L]` | Mover foco entre ventanas |
| `SUPER + SHIFT + T` | Terminal flotante rápida en scratchpad |
| `SUPER + SHIFT + N` | Notas rápidas en Neovim en scratchpad |
| `Ctrl + B` → `F11` | Activar o desactivar modo Broadcast en Tmux |

---

## 📁 Estructura del repositorio

```text
Dotfiles/
├── Documentacion/        # Guías técnicas detalladas por componente
├── eww/                  # Widgets y estilos del panel lateral
├── hypr/                 # Compositor Hyprland, bloqueo, fondos y scripts
├── kitty/                # Configuración de terminal acelerada por GPU
├── mako/                 # Demonio de notificaciones Wayland
├── nvim/                 # Configuración modular de Neovim con Lazy y Mason
├── pypr/                 # Scratchpads rápidos
├── rofi/                 # Lanzador y menú interactivo de atajos
├── scripts-SYS/          # Scripts Bash de firewall, systemd y mantenimiento
├── sddm_diagnostico/     # Parches y registro de diagnóstico de SDDM
├── tmux/                 # Configuración de Tmux, TPM y persistencia
├── waybar/               # Barra superior y scripts de telemetría
├── .gitignore
├── LICENSE
└── README.md
```

---

## ⚡ Despliegue rápido mediante symlinks

```bash
# 1. Clonar el repositorio
git clone git@github.com:rovargas98/Dotfiles.git ~/Dotfiles

# 2. Enlazar configuraciones en ~/.config
ln -sf ~/Dotfiles/hypr ~/.config/hypr
ln -sf ~/Dotfiles/kitty ~/.config/kitty
ln -sf ~/Dotfiles/tmux/tmux.conf ~/.tmux.conf
ln -sf ~/Dotfiles/tmux ~/.config/tmux
ln -sf ~/Dotfiles/waybar ~/.config/waybar
ln -sf ~/Dotfiles/mako ~/.config/mako
ln -sf ~/Dotfiles/nvim ~/.config/nvim
ln -sf ~/Dotfiles/eww ~/.config/eww
ln -sf ~/Dotfiles/rofi ~/.config/rofi
ln -sf ~/Dotfiles/pypr ~/.config/pypr

# 3. Aplicar permisos de ejecución a los scripts
chmod +x ~/Dotfiles/scripts-SYS/*.sh
chmod +x ~/Dotfiles/waybar/scripts/*.sh
chmod +x ~/Dotfiles/hypr/scripts/*.sh
```
