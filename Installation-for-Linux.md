# Installation for Linux

[Home](./Home) · [Quick start](./Quick-Start) · [Illustrated tutorial](./Your-First-Molecule) · [日本語](./Installation-for-Linux-JP)

Install the alpha app with `python -m pip install MoleditPy==5.0.0a1`. The MoleditPy 5 shortcut helper is not published on PyPI yet. The optional helper steps below explicitly install its migration branch and require Git. The app runs without that helper.


## On this page

- [Commands and the Python environment](#commands-and-the-python-environment)
- [Method A: moleditpy-installer (recommended)](#method-a-moleditpy-installer-recommended)
- [Method B: Manual venv + pip](#method-b-manual-venv--pip)
- [See also](#see-also)

## Commands and the Python environment

**Prefer `python -m moleditpy_installer`.** The console command `moleditpy-installer` is also supported and starts the same installer. The module form uses the Python you selected and avoids relying on the console script being on `PATH`. Install with `python -m pip install "moleditpy-installer @ git+https://github.com/HiroYokoyama/python_molecular_editor_installer.git@migrate/unified-moleditpy-5#subdirectory=moleditpy-installer"`, using pip from the same Python environment.

Below, `python` means the interpreter of the intended environment. On macOS/Linux outside an activated environment, use `python3` or the environment's explicit Python path. The [Quick start](./Quick-Start) shows the two-line install and setup procedure; a virtual environment is a separate option.

MoleditPy 5 uses the same `moleditpy` package on Windows, macOS, and Linux. It supports Python 3.9–3.14 and uses PySide6-Essentials. Open Babel is not a core dependency or bundled library. For an existing Linux installation, remove `moleditpy-linux` and `openbabel-wheel` before installing the unified package. Core conversion uses RDKit with Direct fallback; additional optimizer engines require separate plugins.

> **New to Python?** If `python --version` (or `python3 --version`) does not work, set up Python and pip first: **[Installing Python and pip](./Installing-Python-and-pip)**.

MoleditPy supports **Python 3.9–3.14**. The GUI uses PySide6-Essentials: pip selects Qt 6.9 on Python 3.9 and Qt 6.10–6.11 on newer supported interpreters.

> **Before you start — launch problems on Linux are common.** Linux desktops vary enormously (X11 vs Wayland, GPU driver, Mesa version, VM or remote session), and MoleditPy builds its 3D view directly on OpenGL/VTK at startup with no fallback. A blank window or an outright crash on the first launch happens fairly often, and it is almost always the graphics stack rather than a failed install. If it happens to you, see **[Blank window or GL errors on launch](#blank-window-or-gl-errors-on-launch)** below before reinstalling anything.

### Prerequisites

* Python 3.x is installed.  
* pip is available; venv is needed only if you choose a virtual environment.

## Method A: moleditpy-installer (recommended)

`moleditpy-installer` installs `moleditpy` on every platform and can register an application-menu `.desktop` entry, a Desktop shortcut, and the `.pmeprj` MIME type/file association.

1. Run these two lines in order:
   ```bash
   python -m pip install "moleditpy-installer @ git+https://github.com/HiroYokoyama/python_molecular_editor_installer.git@migrate/unified-moleditpy-5#subdirectory=moleditpy-installer"
   python -m moleditpy_installer
   ```
   This also installs the unified `moleditpy` package automatically. Choose components in the terminal installer and press **Install** to configure shortcuts and file associations.
2. Launch with `moleditpy`.

Debian/Ubuntu may need `sudo apt install libxcb-cursor0` for Qt. If the Python command is named `python3`, use `python3 -m moleditpy_installer`.

Virtual-environment setup is a separate option. If the system Python reports `externally-managed-environment`, or you want an isolated environment, use Method B below or the [Python and pip guide](./Installing-Python-and-pip).

See the [Installer README](https://github.com/HiroYokoyama/python_molecular_editor_installer) for options or [Shortcut (Linux)](./Shortcut-Linux) for a manual launcher.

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
   python -m pip install MoleditPy==5.0.0a1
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
python -m pip install MoleditPy==5.0.0a1
```

```bash
python -m moleditpy_installer --uninstall   # if you used the installer for shortcuts/MIME registration
python -m pip uninstall moleditpy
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
