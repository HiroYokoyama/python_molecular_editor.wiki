# Installing Python and pip

[Home](./Home) · [Quick start](./Quick-Start) · [Illustrated tutorial](./Your-First-Molecule) · [日本語](./Installing-Python-and-pip-JP)

MoleditPy is installed with `pip`, so you need a working Python first. This page covers getting Python and pip onto Windows, macOS and Linux, and the problems people most often hit along the way. If you already have Python, check the version below and go straight to your platform's installation page.

MoleditPy supports **Python 3.9 through 3.14**. Any of them works; a recent version such as 3.12 or 3.13 is a good choice.

> **Prefer conda?** If you use Anaconda or Miniconda, you already have Python and pip. Follow the Conda method on the [Windows](./Installation-for-Windows) or [macOS](./Installation-for-macOS) page instead.

-----


## On this page

- [Check what you have](#check-what-you-have)
- [Windows](#windows)
- [macOS](#macos)
- [Linux](#linux)
- [Next steps](#next-steps)
- [Troubleshooting](#troubleshooting)
- [See also](#see-also)

## Check what you have

Open a terminal (Windows: **PowerShell** or **Command Prompt**; macOS: **Terminal**) and run:

```bash
python --version
python -m pip --version
```

On macOS and Linux the command is usually `python3`:

```bash
python3 --version
python3 -m pip --version
```

If both print a version and the Python version is 3.9–3.14, you are ready — skip to [Next steps](#next-steps).

> **Use `python -m pip`, not bare `pip`.** If more than one Python is installed, `pip` may belong to a different one than `python`, and MoleditPy ends up installed somewhere you are not running. `python -m pip` always uses the Python you named. The commands on this page follow that rule.

-----

## Windows

1. Download the installer from **[python.org/downloads](https://www.python.org/downloads/)**.
2. Run it and, on the first screen, tick **"Add python.exe to PATH"** before clicking **Install Now**. pip is included.
3. Open a **new** PowerShell window and check:

   ```powershell
   python --version
   python -m pip --version
   ```

If `python` is still not found, the Python Launcher always works: use `py` in place of `python` (for example `py -m pip install "moleditpy-installer @ git+https://github.com/HiroYokoyama/python_molecular_editor_installer.git@migrate/unified-moleditpy-5#subdirectory=moleditpy-installer"`).

### Typing `python` opens the Microsoft Store

Windows ships a placeholder `python` command that opens the Store. Either install Python from python.org as above, or turn the placeholder off: **Settings › Apps › Advanced app settings › App execution aliases**, and switch off **python.exe** and **python3.exe**.

-----

## macOS

macOS may already have a `python3` command, but it belongs to Apple's developer tools and can be older than you want. Install your own Python with one of these:

**Option 1: python.org installer (recommended)**

1. Download the macOS installer from **[python.org/downloads](https://www.python.org/downloads/)** and run it.
2. When it finishes, a Finder window opens on **/Applications/Python 3.x**. Double-click **Install Certificates.command** in it. **Do not skip this step** — see [SSL certificate errors on macOS](#ssl-certificate-errors-on-macos) for why.
3. Open a new Terminal window and check:

   ```bash
   python3 --version
   python3 -m pip --version
   ```

**Option 2: Homebrew**

If you use [Homebrew](https://brew.sh/):

```bash
brew install python
```

Homebrew's Python uses Homebrew's own certificates, so the certificate step above is not needed. Homebrew's Python refuses `pip install` into itself ([externally-managed-environment](#error-externally-managed-environment)), so install MoleditPy into a virtual environment.

-----

## Linux

Most distributions include Python 3. Install pip and the `venv` module from the package manager:

```bash
# Debian / Ubuntu
sudo apt update
sudo apt install python3 python3-pip python3-venv

# Fedora
sudo dnf install python3 python3-pip
```

Recent distributions block `pip install` into the system Python ([externally-managed-environment](#error-externally-managed-environment)), so install MoleditPy into a virtual environment — see **Method B** on [Installation for Linux](./Installation-for-Linux).

-----

## Next steps

Install MoleditPy with:

```bash
python -m pip install "moleditpy-installer @ git+https://github.com/HiroYokoyama/python_molecular_editor_installer.git@migrate/unified-moleditpy-5#subdirectory=moleditpy-installer"
python -m moleditpy_installer
```

(`python3` on macOS and Linux.) The platform pages explain the options and how to upgrade and uninstall:

- [Installation for Windows](./Installation-for-Windows)
- [Installation for macOS](./Installation-for-macOS)
- [Installation for Linux](./Installation-for-Linux)

-----

## Troubleshooting

### SSL certificate errors on macOS

**Symptom:** MoleditPy itself installs and works normally, but **plugins that connect to the internet do not** — for example the Plugin Installer cannot load the plugin list, PubChem name lookups fail, and AI chat plugins cannot reach their service. The plugin's error message, the log, or the terminal contains:

```
[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed
```

often followed by `unable to get local issuer certificate`.

**Cause:** the python.org installer for macOS does not set up the root certificates that Python uses to check HTTPS connections. `pip` is not affected, because it carries its own certificate bundle — which is why installing MoleditPy succeeds and only the plugins' own connections fail.

**Fix:** run the certificate installer that came with Python. Double-click **Install Certificates.command** in **/Applications/Python 3.x** (use the folder for the version you installed), or run it from Terminal, adjusting the version number:

```bash
open "/Applications/Python 3.13/Install Certificates.command"
```

Then restart MoleditPy. If you install another Python version later, run that version's **Install Certificates.command** too.

Pythons from Homebrew or conda do not have this problem.

### Network errors behind a proxy or firewall

On a university or company network, downloads can fail with timeouts or `ProxyError`. If your network uses an HTTP proxy, give it to pip:

```bash
python -m pip install --proxy http://proxy.example.com:8080 "moleditpy-installer @ git+https://github.com/HiroYokoyama/python_molecular_editor_installer.git@migrate/unified-moleditpy-5#subdirectory=moleditpy-installer"
```

To let MoleditPy and its plugins use the proxy too, set it in the environment before starting the app:

```bash
# macOS / Linux
export HTTPS_PROXY=http://proxy.example.com:8080
export HTTP_PROXY=http://proxy.example.com:8080
```

```powershell
# Windows (PowerShell)
$env:HTTPS_PROXY = "http://proxy.example.com:8080"
$env:HTTP_PROXY = "http://proxy.example.com:8080"
```

Ask your IT department for the proxy address. If the network inspects HTTPS traffic with its own certificate, you will also see `CERTIFICATE_VERIFY_FAILED`; IT can give you that certificate to install.

### `pip: command not found` / `'pip' is not recognized`

Use `python -m pip` (or `python3 -m pip`, or `py -m pip` on Windows). If that also fails, pip is missing: reinstall Python from python.org, or on Linux install the `python3-pip` package.

### `error: externally-managed-environment`

Your system or Homebrew Python is protected from `pip install`. Create a virtual environment and install MoleditPy into it:

```bash
python3 -m venv ~/moleditpy-env
source ~/moleditpy-env/bin/activate
python -m pip install "moleditpy-installer @ git+https://github.com/HiroYokoyama/python_molecular_editor_installer.git@migrate/unified-moleditpy-5#subdirectory=moleditpy-installer"
```

Activate the environment (`source ~/moleditpy-env/bin/activate`) each time before running `moleditpy` from a terminal; the shortcut created by `moleditpy-installer` remembers the environment for you.

### Wrong Python version

`moleditpy` needs Python 3.9–3.14. If pip says it cannot find a matching version, check `python --version`. On Windows, `py -0` lists every installed Python and `py -3.13 -m pip ...` picks one; on macOS and Linux, call a specific version such as `python3.13`.

## See also

- [Installation for Windows](./Installation-for-Windows) / [macOS](./Installation-for-macOS) / [Linux](./Installation-for-Linux) / [with Docker](./Installation-with-Docker)
- [Troubleshooting Common Issues](./Troubleshooting-Common-Issues)
