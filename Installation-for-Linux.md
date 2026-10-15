# Installation for Linux

[Home](./Home) · [Quick start](./Quick-Start) · [Illustrated tutorial](./Your-First-Molecule) · [日本語](./Installation-for-Linux-JP)


## On this page

- [Commands and the Python environment](#commands-and-the-python-environment)
- [Method A: moleditpy-installer (recommended)](#method-a-moleditpy-installer-recommended)
- [Method B: Manual venv + pip](#method-b-manual-venv--pip)
- [See also](#see-also)

## Commands and the Python environment

**Prefer `python -m moleditpy_installer`.** The console command `moleditpy-installer` is also supported and starts the same installer. The module form uses the Python you selected and avoids relying on the console script being on `PATH`. Install with that interpreter too: `python -m pip install moleditpy-installer`.

Below, `python` means the interpreter of the intended environment. On macOS/Linux outside an activated environment, use `python3` or the environment's explicit Python path. For copyable commands that create an isolated environment, use the [Quick start](./Quick-Start).

On Linux, MoleditPy is distributed as a separate package, **`moleditpy-linux`**, which ships with Open Babel disabled. This avoids segmentation faults caused by conflicts between Open Babel's native libraries and the system/Qt libraries on many distributions — this is still the current, recommended package for Linux (the plain `moleditpy` PyPI package is built for Windows/macOS only). Because Open Babel is unavailable, 2D-to-3D conversion and force-field optimization on Linux always use the RDKit backend (or Direct mode); see **[Tips for 2D-to-3D conversion](./Tips-for-2D-to-3D-conversion)**.

> **New to Python?** If `python --version` (or `python3 --version`) does not work, set up Python and pip first: **[Installing Python and pip](./Installing-Python-and-pip)**.

MoleditPy supports **Python 3.9 through 3.14** (`requires-python = ">=3.9, <3.15"`). On Python 3.9 specifically, PyQt6 is pinned to `<6.10` (all other supported versions use `<6.12`); pip resolves this automatically.

> **Before you start — launch problems on Linux are common.** Linux desktops vary enormously (X11 vs Wayland, GPU driver, Mesa version, VM or remote session), and MoleditPy builds its 3D view directly on OpenGL/VTK at startup with no fallback. A blank window or an outright crash on the first launch happens fairly often, and it is almost always the graphics stack rather than a failed install. If it happens to you, see **[Blank window or GL errors on launch](#blank-window-or-gl-errors-on-launch)** below before reinstalling anything.

### Prerequisites

* Python 3.x is installed.  
* pip and venv are available.

## Method A: moleditpy-installer (recommended)

`moleditpy-installer` installs `moleditpy-linux` automatically (it detects Linux via `sys_platform == 'linux'`) and can register an application-menu `.desktop` entry, a Desktop shortcut, and the `.pmeprj` MIME type/file association.

1. Create and activate a virtual environment (recommended, keeps the install isolated):
   ```bash
   python3 -m venv moleditpy
   source moleditpy/bin/activate
   ```
2. Install the installer (this pulls in `moleditpy-linux` as a dependency):
   ```bash
   python -m pip install moleditpy-installer
   ```
3. Install the system dependency needed for Qt:
   ```bash
   sudo apt install libxcb-cursor0   # Debian/Ubuntu based systems
   ```
4. Run the installer:
   ```bash
   python -m moleditpy_installer
   ```
   In an interactive terminal this opens a TUI where you pick the components (Desktop shortcut, application-menu entry, `.pmeprj` file association) and scope (per-user `~/.local/share/applications`, honoring `XDG_DATA_HOME`, or system-wide `/usr/share/applications` with `sudo moleditpy-installer --system`). For scripted use: `moleditpy-installer --no-tui`. The launcher runs in a terminal window so output/errors stay visible.
5. Launch:
   ```bash
   moleditpy
   ```

See the [moleditpy-installer README](https://github.com/HiroYokoyama/python_molecular_editor_installer) for the full option list, or **[Shortcut (Linux)](./Shortcut-Linux)** to build the `.desktop` entry manually.

## Method B: Manual venv + pip

1. Create and activate a virtual environment  
   Open a terminal and run the following commands to create and activate a new virtual environment named moleditpy.  
   ```shell
   python3 -m venv moleditpy  
   source moleditpy/bin/activate
   ```
2. Install the package  
   Install the dedicated Linux package using pip.  
   ```bash
   python -m pip install moleditpy-linux
   ```

3. Install system dependencies  
   This OS-level library might be required for Qt to function correctly.  
   \# For Debian/Ubuntu based systems  
   ```bash
   sudo apt install libxcb-cursor0
   ```
4. Run the application  
   You can now launch the application by typing its name in the terminal.  
   ```bash
   moleditpy  
   ```
   Confirm the installed version with `moleditpy --version`.

### Upgrading and uninstalling

```bash
python -m pip install --upgrade moleditpy-linux
```

```bash
python -m moleditpy_installer --uninstall   # if you used the installer for shortcuts/MIME registration
python -m pip uninstall moleditpy-linux
```

### Blank window or GL errors on launch

If the app fails to render or crashes on launch even after `libxcb-cursor0` is installed, two environment variables cover the usual causes. They address *different* problems and are independent, so depending on your setup you may need one, the other, or **both** — WSLg, or a VM running a Wayland desktop on software rendering, meets both conditions at once:

```bash
# 1. Wayland session: force Qt onto the X11 (xcb) platform plugin
QT_QPA_PLATFORM=xcb moleditpy

# 2. Software rendering / VM / remote desktop: raise the OpenGL version Mesa reports
MESA_GL_VERSION_OVERRIDE=3.2 MESA_GLSL_VERSION_OVERRIDE=150 moleditpy

# 3. Both conditions apply (e.g. WSLg, or a Wayland VM without GPU passthrough)
QT_QPA_PLATFORM=xcb MESA_GL_VERSION_OVERRIDE=3.2 MESA_GLSL_VERSION_OVERRIDE=150 moleditpy
```

Written this way the variable applies to **that one launch only** — nothing is written to your shell config or to the system, so a failed attempt leaves no trace and you can safely try each form. Make it permanent only once you know which one you need (see the end of this section).

**When each one applies:**

- `QT_QPA_PLATFORM=xcb` is for **Wayland sessions** where Qt's wayland plugin misbehaves. Check with `echo $XDG_SESSION_TYPE`. This is not tied to a distro version — GNOME has defaulted to Wayland on Ubuntu since 22.04 and on Fedora for much longer. Note that forcing `xcb` routes the window through XWayland, so HiDPI and fractional scaling may look worse; only use it if you actually need it.
- `MESA_GL_VERSION_OVERRIDE` / `MESA_GLSL_VERSION_OVERRIDE` are for environments where Mesa's **compatibility profile** reports a lower OpenGL version than the 3D view's VTK pipeline needs — typically software rendering (llvmpipe), a virtual machine, VNC/remote desktop, WSLg, or an old integrated GPU driver. Check with `glxinfo | grep "OpenGL version"`. These variables *pin* the reported version, so on a machine whose driver already reports 4.x they will lower it and cost you rendering features. Don't set them unless the version really is too low.

Use the two checks above to decide what applies to your machine; if a single variable doesn't fix it and both checks match, use them together. Once you know what you need, make it permanent: add the `export` lines to your `~/.bashrc` for terminal launches, and bake the same variables into your `.desktop` launcher's `Exec=` line (`Exec=env QT_QPA_PLATFORM=xcb moleditpy %f`, adding the Mesa variables if you need those too) — see [Shortcut (Linux)](./Shortcut-Linux). See [Troubleshooting Common Issues](./Troubleshooting-Common-Issues) if none of this resolves it.

### Raspberry Pi

If MoleditPy crashes on launch or fails to render on Raspberry Pi OS, see [Troubleshooting Launch Issues on Raspberry Pi](./Troubleshooting-Launch-Issues-on-Raspberry-Pi).

## See also

- [Shortcut (Linux)](./Shortcut-Linux) — creating a `.desktop` launcher and file association by hand
- [Installation for Windows](./Installation-for-Windows) / [macOS](./Installation-for-macOS) / [with Docker](./Installation-with-Docker)
- [Troubleshooting Common Issues](./Troubleshooting-Common-Issues)
- [Troubleshooting Launch Issues on Raspberry Pi](./Troubleshooting-Launch-Issues-on-Raspberry-Pi)
