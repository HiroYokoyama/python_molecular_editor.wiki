# Quick start: install and launch MoleditPy

[Home](./Home) · [Quick start](./Quick-Start) · [Illustrated tutorial](./Your-First-Molecule) · [日本語](./Quick-Start-JP)

Install the alpha app with `python -m pip install MoleditPy==5.0.0a1`. The MoleditPy 5 shortcut helper is not published on PyPI yet. The optional helper steps below explicitly install its migration branch and require Git. The app runs without that helper.

Start here for a fresh installation. You need Python **3.9–3.14** and a graphical desktop. If Python is missing, follow [Installing Python and pip](./Installing-Python-and-pip) first.

For the 5.0 alpha, install the explicit prerelease with `python -m pip install MoleditPy==5.0.0a1`; an ordinary upgrade keeps selecting stable releases.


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
| Python environment, plugins, and package updates | Install the explicit MoleditPy alpha below; the package is shared across OSes |
| Windows application without setting up Python | [Windows standalone installer](https://hiroyokoyama.github.io/python_molecular_editor/windows-installer/windows_installer) |
| Apple Silicon application without setting up Python | [macOS standalone bundle](https://hiroyokoyama.github.io/python_molecular_editor/macos-installer/macos_installer) |
| Container environment | [Docker guide](./Installation-with-Docker); a working GUI/display connection is still needed |

The standalone Windows/macOS packages omit Open Babel and pip. Plugins that need additional Python packages require a Python-based installation instead.

## Windows: PowerShell

Run these two lines in order in a terminal. Creating a virtual environment is not a required first step.

```powershell
python -m pip install MoleditPy==5.0.0a1
moleditpy
```

The first line installs the alpha application. The second launches it; shortcut setup is optional below.

## macOS and Linux: Terminal

```bash
python -m pip install MoleditPy==5.0.0a1
moleditpy
```

If your Python command is named `python3`, use it in the installation command. Use `pip` and `python` from the same Python environment.

A virtual environment is an option when needed. If Linux reports `externally-managed-environment`, follow the virtual-environment instructions in [Python and pip troubleshooting](./Installing-Python-and-pip), then run the same two lines inside it.

Debian/Ubuntu may also need `sudo apt install libxcb-cursor0` for Qt. For python.org Python on macOS, run **Install Certificates.command**. See the [Windows](./Installation-for-Windows), [macOS](./Installation-for-macOS), and [Linux](./Installation-for-Linux) pages for platform details.

## What happens in the installer?

For optional shortcut setup, install the unpublished migration helper from Git.

```bash
python -m pip install "moleditpy-installer @ git+https://github.com/HiroYokoyama/python_molecular_editor_installer.git@migrate/unified-moleditpy-5#subdirectory=moleditpy-installer"
```


The installer opens an interactive terminal interface. Choose components, then press **Install**. Defaults are application-menu entry **on**, `.pmeprj` association **on**, Desktop shortcut **off**, and per-user scope. It creates a launcher; it does not replace the Python environment.

Both installer launch commands below are supported:

```bash
python -m moleditpy_installer
moleditpy-installer
```

**Prefer `python -m moleditpy_installer`**: it uses the Python you selected even when the `moleditpy-installer` command is missing from `PATH`. Install into that same interpreter with `pip install "moleditpy-installer @ git+https://github.com/HiroYokoyama/python_molecular_editor_installer.git@migrate/unified-moleditpy-5#subdirectory=moleditpy-installer"`. The package name uses a hyphen; the Python module uses an underscore. If multiple Python versions are installed, `python -m pip install "moleditpy-installer @ git+https://github.com/HiroYokoyama/python_molecular_editor_installer.git@migrate/unified-moleditpy-5#subdirectory=moleditpy-installer"` can target the Python used for the installer.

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

If you chose to use a virtual environment, activate it before running these commands.

Safe mode skips all plugin loading. It keeps the built-in 2D drawing, 3D conversion, measurement, and export tools available. Start normally to use plugins. If the app opens, continue with [Your first molecule](./Your-First-Molecule), an illustrated walkthrough.

## Update or remove

Activate the same environment before using these commands; or substitute its explicit Python path:

```bash
# Windows/macOS
python -m pip install MoleditPy==5.0.0a1
python -m pip install "moleditpy-installer @ git+https://github.com/HiroYokoyama/python_molecular_editor_installer.git@migrate/unified-moleditpy-5#subdirectory=moleditpy-installer"
# Linux
python -m pip install MoleditPy==5.0.0a1
python -m pip install "moleditpy-installer @ git+https://github.com/HiroYokoyama/python_molecular_editor_installer.git@migrate/unified-moleditpy-5#subdirectory=moleditpy-installer"
# Refresh the launcher after an environment/path change
python -m moleditpy_installer
```

Before removing the environment, remove its launchers and associations with `python -m moleditpy_installer --uninstall`. This does **not** uninstall the app package. Use `python -m pip uninstall moleditpy` on every platform to remove the app itself.

## If something fails

| Symptom | Next step |
| --- | --- |
| `moleditpy-installer` is not recognized | Use the selected interpreter with `-m moleditpy_installer` |
| `No module named moleditpy_installer` | Install with that exact interpreter's `-m pip`; a different Python may hold the package |
| Installer cannot locate MoleditPy | Use `--check`, then `--exe-path` with the environment's `moleditpy` executable or Scripts/bin folder |
| Window crashes or 3D is blank | Try `--safe`, then follow [Troubleshooting](./Troubleshooting-Common-Issues); safe mode does not replace graphics drivers |
| Linux package conflict | Use the unified MoleditPy 5 package; Open Babel is not loaded by the core |
