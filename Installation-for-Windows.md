# Installation for Windows

[Home](./Home) · [Quick start](./Quick-Start) · [Illustrated tutorial](./Your-First-Molecule) · [日本語](./Installation-for-Windows-JP)

Install the alpha app with `python -m pip install MoleditPy==5.0.0a1`. The MoleditPy 5 shortcut helper is not published on PyPI yet. The optional helper steps below explicitly install its migration branch and require Git. The app runs without that helper.


## On this page

- [Commands and the Python environment](#commands-and-the-python-environment)
- [Method A: moleditpy-installer (recommended)](#method-a-moleditpy-installer-recommended)
- [Method B: Conda environment](#method-b-conda-environment)
- [See also](#see-also)

## Commands and the Python environment

**Prefer `python -m moleditpy_installer`.** The console command `moleditpy-installer` is also supported and starts the same installer. The module form uses the Python you selected and avoids relying on the console script being on `PATH`. Install with `python -m pip install "moleditpy-installer @ git+https://github.com/HiroYokoyama/python_molecular_editor_installer.git@migrate/unified-moleditpy-5#subdirectory=moleditpy-installer"`, using pip from the same Python environment.

Below, `python` means the interpreter of the intended environment. On macOS/Linux outside an activated environment, use `python3` or the environment's explicit Python path. The [Quick start](./Quick-Start) shows the two-line install and setup procedure; a virtual environment is a separate option.

MoleditPy supports **Python 3.9–3.14**. The GUI uses PySide6-Essentials: pip selects Qt 6.9 on Python 3.9 and Qt 6.10–6.11 on newer supported interpreters.

> **New to Python?** If `python --version` (or `python3 --version`) does not work, set up Python and pip first: **[Installing Python and pip](./Installing-Python-and-pip)**.

There are two supported ways to install MoleditPy on Windows:

* **Recommended: `moleditpy-installer`** — installs the `moleditpy` package for you and can create a Start Menu/Desktop shortcut and register the `.pmeprj` file association. See [Method A](#method-a-moleditpy-installer-recommended) below.
* **Conda-based install** — a manually managed environment, useful if you want to pin exact dependency versions or already use Conda. See [Method B](#method-b-conda-environment).

-----

## Method A: moleditpy-installer (recommended)

1.  **Install the Python package**

    Open a terminal (PowerShell, Command Prompt, or a Conda Prompt) and run:

    ```powershell
    python -m pip install "moleditpy-installer @ git+https://github.com/HiroYokoyama/python_molecular_editor_installer.git@migrate/unified-moleditpy-5#subdirectory=moleditpy-installer"
    ```

    This automatically installs the `moleditpy` package (the Windows/macOS build) as a dependency.

2.  **Run the installer**

    ```powershell
    python -m moleditpy_installer
    ```

    In an interactive terminal this opens a TUI where you pick the components (Desktop shortcut, application-menu entry, `.pmeprj` file association) and the scope (per-user or system-wide), then press **Install**. Defaults: Desktop shortcut **off**, Start Menu entry **on**, file association **on**, per-user scope.

    For scripted/non-interactive installs, skip the TUI with explicit flags, e.g.:

    ```powershell
    python -m moleditpy_installer --no-tui        # install with the defaults
    python -m moleditpy_installer --desktop       # also create a Desktop shortcut
    # From an elevated (Run as Administrator) prompt, for a system-wide install:
    python -m moleditpy_installer --system
    ```

3.  **Launch**

    ```powershell
    moleditpy
    ```

4.  **Upgrade**

    ```powershell
    python -m pip install MoleditPy==5.0.0a1
python -m pip install "moleditpy-installer @ git+https://github.com/HiroYokoyama/python_molecular_editor_installer.git@migrate/unified-moleditpy-5#subdirectory=moleditpy-installer"
    ```

5.  **Uninstall**

    ```powershell
    python -m moleditpy_installer --uninstall
    python -m pip uninstall moleditpy
    ```

    `moleditpy-installer --uninstall` removes the shortcuts and file association only; `python -m pip uninstall moleditpy` removes the application itself.

See the [moleditpy-installer README](https://github.com/HiroYokoyama/python_molecular_editor_installer) for the full option list (`--check`, `--version`, `--help`), or the **[Shortcut (Windows)](./Shortcut-Windows)** page if you'd rather set up the shortcut and file association manually.

-----

## Method B: Conda environment

This procedure is designed to ensure library compatibility, which can often be an issue with GUI applications, by replicating the development environment and required library versions as closely as possible.

### Prerequisites

* Anaconda or Miniconda must be installed on your PC.


### Step 1: create and activate a new Conda environment

First, create a clean virtual environment dedicated to moleditpy.

1. Open the Conda Prompt  
   Find and launch "Anaconda Prompt" or "Miniconda Prompt" from the Windows Start Menu.  
2. Create a New Environment  
   Create an environment named moleditpy-env specifying a compatible Python version (e.g., 3.12).  
   ```powershell
   conda create -n moleditpy-env python=3.12
   ```

   * If prompted with Proceed (\[y\]/n)?, type y and press Enter.  
3. Activate the Created Environment  
   All subsequent operations will be performed within this new environment.  
   ```powershell
   conda activate moleditpy-env
   ```
   Confirm that the command prompt line now starts with (moleditpy-env).

### Step 2: install moleditpy

With all the necessary dependencies in place, install moleditpy itself using pip.

1. Install moleditpy with pip  
   Run the following command in the activated conda environment.  
   ```powershell
   python -m pip install MoleditPy==5.0.0a1
   ```
   Let pip resolve the version bounds declared by MoleditPy, rather than applying an old dependency lock to a different Python version. Check the installed environment with:
   ```powershell
   python -m pip check
   ```

### Step 3: launch moleditpy

Once the installation is complete, launch moleditpy as a GUI application. The initial launch may take some time.

1. Run the Launch Command  
   In the command prompt (with moleditpy-env activated), execute the following:  
   ```powershell
   moleditpy
   ```
   If the moleditpy GUI window appears, the environment setup is successful. You can confirm the installed version with `moleditpy --version`.

### Upgrading and uninstalling (Conda method)

```powershell
conda activate moleditpy-env
python -m pip install MoleditPy==5.0.0a1
```

To remove the environment entirely (this also removes moleditpy and every pinned dependency):

```powershell
conda deactivate
conda env remove -n moleditpy-env
```

If you also ran `moleditpy-installer` inside this environment to create a shortcut/file association, run `moleditpy-installer --uninstall` first, since its own uninstall command needs `moleditpy-installer` to still be resolvable on the path.

## See also

- [Shortcut (Windows)](./Shortcut-Windows) — creating a shortcut and file association manually
- [Installation for macOS](./Installation-for-macOS) / [Linux](./Installation-for-Linux) / [with Docker](./Installation-with-Docker)
- [Troubleshooting Common Issues](./Troubleshooting-Common-Issues)
