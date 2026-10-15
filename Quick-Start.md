# Quick start: install and launch MoleditPy

[Home](./Home) · [Quick start](./Quick-Start) · [Illustrated tutorial](./Your-First-Molecule) · [日本語](./Quick-Start-JP)

Start here for a fresh installation. You need Python **3.9–3.14** and a graphical desktop. If Python is missing, follow [Installing Python and pip](./Installing-Python-and-pip) first.


## On this page

- [Choose an installation](#choose-an-installation)
- [Windows: PowerShell](#windows-powershell)
- [macOS and Linux: Terminal](#macos-and-linux-terminal)
- [What happens in the installer?](#what-happens-in-the-installer)
- [Check the installation](#check-the-installation)
- [Update or remove](#update-or-remove)
- [If something fails](#if-something-fails)

## Choose an installation

| Your goal | Route |
| --- | --- |
| Python environment, plugins, and package updates | Install `moleditpy-installer` below; it selects the correct app package for your OS |
| Windows application without setting up Python | [Windows standalone installer](https://hiroyokoyama.github.io/python_molecular_editor/windows-installer/windows_installer) |
| Apple Silicon application without setting up Python | [macOS standalone bundle](https://hiroyokoyama.github.io/python_molecular_editor/macos-installer/macos_installer) |
| Container environment | [Docker guide](./Installation-with-Docker); a working GUI/display connection is still needed |

The standalone Windows/macOS packages omit Open Babel and pip. Plugins that need additional Python packages require a Python-based installation instead.

## Windows: PowerShell

Open a terminal in a folder where you want to keep the environment. Run each command in order:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install moleditpy-installer
.\.venv\Scripts\python.exe -m moleditpy_installer
.\.venv\Scripts\moleditpy.exe
```

Using the environment's interpreter directly avoids changing PowerShell's execution policy to activate a script. If only the Python launcher is available, use `py -m venv .venv` for the first line. Keep this environment folder: the generated shortcut points into it.

## macOS and Linux: Terminal

```bash
python3 -m venv .venv
.venv/bin/python -m pip install moleditpy-installer
.venv/bin/python -m moleditpy_installer
.venv/bin/moleditpy
```

On Debian/Ubuntu, Qt may also need `sudo apt install libxcb-cursor0`. If creating the environment reports that `venv` is missing, install your distribution's Python venv package first. For python.org Python on macOS, run **Install Certificates.command** from its Applications folder so network-enabled plugins can validate HTTPS certificates.

Use the [Windows](./Installation-for-Windows), [macOS](./Installation-for-macOS), or [Linux](./Installation-for-Linux) guide for platform prerequisites, Conda alternatives, and graphics troubleshooting.

## What happens in the installer?

The installer opens an interactive terminal interface. Choose components, then press **Install**. Defaults are application-menu entry **on**, `.pmeprj` association **on**, Desktop shortcut **off**, and per-user scope. It creates a launcher; it does not replace the Python environment.

Both commands below are supported after activating the environment:

```bash
python -m moleditpy_installer
moleditpy-installer
```

**Prefer `python -m moleditpy_installer`**: it uses the Python you selected even when the `moleditpy-installer` command is missing from `PATH`. Install into that same interpreter with `python -m pip install moleditpy-installer`. The package name uses a hyphen; the Python module uses an underscore. Outside an activated environment, use the explicit interpreter paths shown above.

For scripted installation, append `--no-tui`. Other useful options are `--desktop`, `--check`, `--exe-path`, and `--uninstall`:

```bash
python -m moleditpy_installer --check
python -m moleditpy_installer --no-tui --desktop
python -m moleditpy_installer --help
```

## Check the installation

Run the environment's `moleditpy` command with `--version`, then launch with `--safe` if you want to check the built-in editor without plugins:

```bash
moleditpy --version
moleditpy --safe
```

These short commands assume the environment is activated or its executables are on `PATH`. Otherwise append the flags to `.\.venv\Scripts\moleditpy.exe` (Windows) or `.venv/bin/moleditpy` (macOS/Linux).

Safe mode skips all plugin loading. It keeps the built-in 2D drawing, 3D conversion, measurement, and export tools available. Start normally to use plugins. If the app opens, continue with [Your first molecule](./Your-First-Molecule), an illustrated walkthrough.

## Update or remove

Activate the same environment before using these commands; or substitute its explicit Python path:

```bash
# Windows/macOS
python -m pip install --upgrade moleditpy moleditpy-installer
# Linux
python -m pip install --upgrade moleditpy-linux moleditpy-installer
# Refresh the launcher after an environment/path change
python -m moleditpy_installer
```

Before removing the environment, remove its launchers and associations with `python -m moleditpy_installer --uninstall`. This does **not** uninstall the app package. Use `python -m pip uninstall moleditpy` (Windows/macOS) or `python -m pip uninstall moleditpy-linux` (Linux) to remove the app itself.

## If something fails

| Symptom | Next step |
| --- | --- |
| `moleditpy-installer` is not recognized | Use the selected interpreter with `-m moleditpy_installer` |
| `No module named moleditpy_installer` | Install with that exact interpreter's `-m pip`; a different Python may hold the package |
| Installer cannot locate MoleditPy | Use `--check`, then `--exe-path` with the environment's `moleditpy` executable or Scripts/bin folder |
| Window crashes or 3D is blank | Try `--safe`, then follow [Troubleshooting](./Troubleshooting-Common-Issues); safe mode does not replace graphics drivers |
| Linux package conflict | Use `moleditpy-linux`; the installer selects it automatically |
