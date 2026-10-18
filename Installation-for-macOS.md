# Installation for macOS

[Home](./Home) · [Quick start](./Quick-Start) · [Illustrated tutorial](./Your-First-Molecule) · [日本語](./Installation-for-macOS-JP)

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
>
> If you install Python from python.org, run its **Install Certificates.command** afterwards — without it, MoleditPy works but plugins that connect to the internet (the Plugin Installer, PubChem lookups, AI chat, …) fail with `[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed`.

There are two supported ways to install MoleditPy on macOS:

* **Recommended: `moleditpy-installer`** — installs the `moleditpy` package for you and creates a `MoleditPy.app` launcher (in `~/Applications` or `/Applications`) plus the `.pmeprj` file association. See [Method A](#method-a-moleditpy-installer-recommended) below.
* **Conda-based install** — a manually managed environment. See [Method B](#method-b-conda-environment).

-----

## Method A: moleditpy-installer (recommended)

1.  **Install the Python package**

    ```bash
    python -m pip install "moleditpy-installer @ git+https://github.com/HiroYokoyama/python_molecular_editor_installer.git@migrate/unified-moleditpy-5#subdirectory=moleditpy-installer"
    ```

    This automatically installs the `moleditpy` package as a dependency.

2.  **Run the installer**

    ```bash
    python -m moleditpy_installer
    ```

    In an interactive terminal this opens a TUI where you pick the components (Desktop shortcut, `.pmeprj` file association) and scope (per-user `~/Applications` or system-wide `/Applications`), then press **Install**. For scripted use: `moleditpy-installer --no-tui` (defaults), `moleditpy-installer --desktop` (also add a Desktop copy), or `sudo moleditpy-installer --system` (system-wide).

    The generated `MoleditPy.app` pairs the `moleditpy` script with the Python interpreter of its own environment (detected from the adjacent interpreter or the script's shebang), and is ad-hoc code-signed after configuration — required for the app to launch on Apple Silicon. MoleditPy always opens inside a **Terminal window** so Python output and errors stay visible; the first launch shows a one-time macOS consent prompt ("MoleditPy wants access to control Terminal") — click OK.

3.  **Launch**

    Double-click `MoleditPy.app` in Applications, or from the terminal:

    ```bash
    moleditpy
    ```

4.  **Upgrade**

    ```bash
    python -m pip install MoleditPy==5.0.0a1
python -m pip install "moleditpy-installer @ git+https://github.com/HiroYokoyama/python_molecular_editor_installer.git@migrate/unified-moleditpy-5#subdirectory=moleditpy-installer"
    python -m moleditpy_installer          # re-run to refresh the app bundle/signature if needed
    ```

5.  **Uninstall**

    ```bash
    python -m moleditpy_installer --uninstall
    python -m pip uninstall moleditpy
    ```

See the [moleditpy-installer README](https://github.com/HiroYokoyama/python_molecular_editor_installer) for the full option list, or **[Shortcut (macOS)](./Shortcut-MacOS)** to build the `.app` launcher manually with Automator.

-----

## Method B: Conda environment

This procedure is designed to ensure library compatibility, which can often be an issue with GUI applications.

### Prerequisites

* Anaconda or Miniconda must be installed on your Mac.

### Step 1: create and activate a new Conda environment

First, create a clean virtual environment dedicated to moleditpy.

1. **Open Terminal**  
2. Create a New Environment  
   Create an environment named moleditpy-env specifying a compatible Python version (e.g., 3.12).  
   ```shell
   conda create -n moleditpy-env python=3.12
   ```
   * If prompted with Proceed (\[y\]/n)?, type y and press Enter.  
3. Activate the Created Environment  
   All subsequent operations will be performed within this new environment.  
   ```shell
   conda activate moleditpy-env
   ```
   Confirm that the terminal prompt now starts with (moleditpy-env).

### Step 2: install moleditpy

With all the necessary dependencies in place, install moleditpy itself using pip.

1. Install moleditpy with pip  
   Run the following command in the activated conda environment.  
   ```shell
   python -m pip install MoleditPy==5.0.0a1
   ```
   Let pip resolve the version bounds declared by MoleditPy, rather than applying an old dependency lock to a different Python version. Check the installed environment with:
   ```shell
   python -m pip check
   ```

### Step 3: launch moleditpy

Once the installation is complete, launch moleditpy as a GUI application.

1. Run the Launch Command  
   In the terminal (with moleditpy-env activated), execute the following:  
   ```shell
   moleditpy
   ```

   If the moleditpy GUI window appears, the environment setup is successful. Confirm the installed version with `moleditpy --version`.

### Upgrading and uninstalling (Conda method)

```shell
conda activate moleditpy-env
python -m pip install MoleditPy==5.0.0a1
```

To remove the environment entirely:

```shell
conda deactivate
conda env remove -n moleditpy-env
```

## See also

- [Shortcut (macOS)](./Shortcut-MacOS) — creating a shortcut manually
- [Installation for Windows](./Installation-for-Windows) / [Linux](./Installation-for-Linux) / [with Docker](./Installation-with-Docker)
- [Troubleshooting Common Issues](./Troubleshooting-Common-Issues)
