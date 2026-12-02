# Troubleshooting common issues

[Home](./Home) · [Quick start](./Quick-Start) · [Illustrated tutorial](./Your-First-Molecule) · [日本語](./Troubleshooting-Common-Issues-JP)


## On this page

- [Start with a narrow diagnosis](#start-with-a-narrow-diagnosis)
- [Plugins cannot connect to the internet on macOS (CERTIFICATE_VERIFY_FAILED)](#plugins-cannot-connect-to-the-internet-on-macos-certificate_verify_failed)
- [First launch is slow](#first-launch-is-slow)
- [The 3D view is blank, or the app crashes when it opens](#the-3d-view-is-blank-or-the-app-crashes-when-it-opens)
- [A plugin fails to load, or breaks the app on startup](#a-plugin-fails-to-load-or-breaks-the-app-on-startup)
- [The Plugin Installer greys out or won't install a plugin](#the-plugin-installer-greys-out-or-wont-install-a-plugin)
- [File import or export problems](#file-import-or-export-problems)
- [Linux: 3D conversion and Open Babel](#linux-3d-conversion-and-open-babel)
- [Advanced / diagnostic](#advanced--diagnostic)
- [See also](#see-also)

## Start with a narrow diagnosis

| Situation | First check |
| --- | --- |
| Command is missing | Use the same environment's `python -m pip` and `python -m moleditpy_installer` |
| Only normal startup fails | Compare with `moleditpy --safe`, which skips plugin loading |
| Rendering also fails in safe mode | Follow the GPU/Qt/OpenGL steps; safe mode still initializes 3D rendering |
| Only one molecule fails to convert | Check valence, bond orders, charges, and the selected backend |

For a bug report, include the OS, Python and MoleditPy versions, normal/safe-mode comparison, minimal steps, and terminal error. Remove private paths or confidential molecular data first.

This page covers problems you may hit while using MoleditPy day to day — slow startup, the 3D view or a plugin misbehaving, and file import/export failures. If you are debugging a headless install, CI run, or want to enable logging, see the [advanced/diagnostic](#advanced--diagnostic) section at the end.

## Plugins cannot connect to the internet on macOS (`CERTIFICATE_VERIFY_FAILED`)

If MoleditPy itself works but plugins that use the internet (the Plugin Installer, PubChem lookups, AI chat plugins, …) fail with `[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed`, the python.org Python on your Mac has no root certificates installed. Double-click **Install Certificates.command** in **/Applications/Python 3.x** and restart MoleditPy. Details, plus proxy and other network problems: [Installing Python and pip › Troubleshooting](./Installing-Python-and-pip#troubleshooting).

## First launch is slow

This is expected and self-resolving. The very first run after installing (or after upgrading) commonly takes noticeably longer than every run after it, for two independent reasons:

1. **Matplotlib builds its font cache.** The first time Matplotlib (used by several plugins, e.g. NMR/MS/spectrum analyzers) runs on a machine, it scans installed fonts and writes a cache; you may see a console message about this. It only happens once.
2. **Python compiles `.pyc` bytecode caches** for large libraries — RDKit and PyVista/VTK — the first time each is imported after an install or Python-version change.

If launches stay slow on every run, not just the first, that is not this issue — see the next section for 3D/OpenGL-related slowness or failures instead.

## The 3D view is blank, or the app crashes when it opens

MoleditPy's 3D panel is built directly at startup, with no fallback if the underlying OpenGL context or VTK rendering backend can't initialize. Typical causes: no GPU driver, a headless/remote-desktop session without proper GL support, or a broken Mesa/graphics-driver install on Linux. This shows up as an immediate crash with a VTK/OpenGL traceback in the terminal rather than an in-app error message.

What to check:

- **On Linux**, make sure Mesa/OpenGL userspace drivers are installed (`libgl1-mesa-dev` or your distro's equivalent), and that you are not running in an environment with no GPU/software-rendering path at all. Remote sessions (VNC/RDP/X-forwarding) sometimes lack proper GLX support — a local session is the most reliable environment.
- **If you are on a Wayland session** (`echo $XDG_SESSION_TYPE` prints `wayland`), try forcing Qt onto the X11 platform plugin: `QT_QPA_PLATFORM=xcb moleditpy`. Separately, if `glxinfo | grep "OpenGL version"` reports a version below 3.2 — common under software rendering (llvmpipe), a VM, VNC, or WSLg — try `MESA_GL_VERSION_OVERRIDE=3.2 MESA_GLSL_VERSION_OVERRIDE=150 moleditpy`. These fix different causes and are independent — WSLg, or a VM running a Wayland desktop on software rendering, needs both at once. Written inline like this they apply to that one launch only, so they are safe to try; make them permanent (`~/.bashrc`, or the `.desktop` `Exec=` line) once you know which you need. Set only what the checks above call for: the Mesa variables *pin* the reported version and will downgrade a healthy driver. See [Installation for Linux](./Installation-for-Linux).
- If the crash happens only with certain **advanced 3D display styles or effects** (PBR, SSAO, EDL, Depth Peeling — added by the official Advanced Rendering/Cube File Viewer Advanced plugins), switch back to a built-in style (Ball & Stick, CPK, Wireframe, Stick) first, to isolate whether the problem is in the base VTK pipeline or in one of those effects.
- To confirm whether a crash is graphics-related at all, launch with `QT_QPA_PLATFORM=offscreen` set (see [Qt platform plugin errors](#qt-platform-plugin-errors-headlessssh-or-ci) below). If it launches fine that way, the problem is specific to your display/OpenGL setup, not MoleditPy — though note that mode has no visible window, so it only isolates the cause, it isn't a usable workaround for normal desktop use.

## A plugin fails to load, or breaks the app on startup

Open **Plugin > Plugin Manager...** and check the **Status** column:

| Status | Meaning |
| --- | --- |
| **Loaded** (green) | Working normally. |
| **No Entry Point** (gray) | The plugin file defines none of `initialize()`, `run()`, or `autorun()` — it did nothing, by design or by mistake in the plugin itself. |
| **Pending** (gray) | Installed in this dialog and not loaded yet; it loads when the dialog closes or on **Reload Plugins** (5.3.3+). |
| **Error (Init): ...** / **Error (Autorun): ...** (red) | The plugin's `initialize()`/`autorun()` raised an exception during startup; the message is shown in that cell, and the full traceback is written to the log (console, or the log file if enabled — see [Log files and debug logging](#log-files-and-debug-logging)). |
| *(missing entirely)* | A plugin whose file fails to even import (a syntax error, a missing required third-party package, etc.) never appears in this table at all — it is caught, logged as a warning, and silently skipped. If you expect a plugin to appear and it doesn't, check the console output or log file for a `Failed to load plugin ...` warning. |

**Reload Plugins** in the same dialog re-scans and re-executes everything without restarting — useful after fixing a plugin file in place.

If a plugin's failure is severe enough to crash MoleditPy before you can even reach the Plugin Manager, launch with:

```bash
moleditpy --safe
```

This skips loading every plugin (no plugin file is even read), so you can get back into a working app, remove or investigate the offending plugin from `~/.moleditpy/plugins/` (or via **Open Plugin Folder** if you can reach it in a working session), and relaunch normally. See [Using Plugins](./Using-Plugins) and [Command-Line Options](./Command-Line-Options) for more on safe mode.

## The Plugin Installer greys out or won't install a plugin

If a plugin is greyed out or won't install through the Plugin Installer plugin, it is most likely one of:

| Cause | What it means |
| --- | --- |
| `supported_moleditpy_version` | The plugin declares a version range for the main app that your installed MoleditPy doesn't satisfy. |
| `supported_python_version` | Same idea, for your Python interpreter. |
| `supported_os` | Some plugins are restricted to operating systems where their backend can actually run — for example, the PySCF Calculator plugin lists only macOS/Linux/WSL, because PySCF itself is documented to be unreliable to install on Windows. |
| Missing Python dependency | The Installer checks each plugin's declared dependencies and offers a "Copy install command" you can run yourself (e.g. `python -m pip install pyscf geometric`) before the plugin will actually function, even if the plugin file installs successfully. |
| SHA-256 mismatch | A mismatch between the downloaded file and the registry's recorded hash hard-blocks installation outright — this deliberately prevents installing a file that differs from the reviewed version recorded in the registry. It usually means either a corrupted download or a stale local copy of the registry; try again. |

## File import or export problems

| Symptom | Likely cause | What to do |
| --- | --- | --- |
| **MOL Import Error** dialog when opening a `.mol`/`.sdf` file | The file is corrupted, hand-edited into an invalid state, or isn't actually a MOL/SDF file | Re-export the file from its original source; check that the extension matches the actual content |
| **Invalid SMILES** / **Invalid InChI** on the status bar | The typed string doesn't parse under RDKit's rules | Double-check the string; this is reported on the status bar, not a popup, so it's easy to miss |
| **"This file is not a valid PME Project format."** when opening a `.pmeprj` | The file isn't a MoleditPy project file, or its `"format"` marker was altered | Confirm you're opening a genuine `.pmeprj`; a mismatched `"version"` field still loads with a warning rather than failing outright |
| `.pmeraw` file won't open, or you're wary of opening one | This is the legacy Python-pickle format; MoleditPy rejects any code embedded in it, and reports such a file as "Invalid project file format" | Only open `.pmeraw` files you created yourself; prefer `.pmeprj` for anything you share with others |
| **Import XYZ Charge** dialog appears when importing a `.xyz` file | RDKit couldn't determine bonds automatically from geometry alone at charge 0 | Enter the correct total molecular charge, or click **Skip chemistry** to fall back to distance-based bond estimation |

See [File Formats and Import/Export](./File-Formats-and-Import-Export) for the full list of formats MoleditPy reads and writes, and what each plugin adds on top.

## Linux: 3D conversion and Open Babel

MoleditPy 5 uses the same `moleditpy` package on Windows, macOS, and Linux. It supports Python 3.9–3.15 and uses PySide6-Essentials. Open Babel is not a core dependency or bundled library. For an existing Linux installation, remove `moleditpy-linux` and `openbabel-wheel` before installing the unified package. Core conversion uses RDKit with Direct fallback; additional optimizer engines require separate plugins.

## Advanced / diagnostic

The rest of this page is for headless environments, CI, and debugging with logs — most users will not need it.

### Qt platform plugin errors (headless/SSH, or CI)

If you run `moleditpy` over SSH, inside a container, or on a CI runner with no display attached, Qt's default platform backend (`xcb` on Linux) cannot initialize, and PySide6 fails to start with an error mentioning the Qt platform plugin. Set:

```bash
export QT_QPA_PLATFORM=offscreen
moleditpy
```

`QT_QPA_PLATFORM` is not read by MoleditPy's own code at all — it is consumed by Qt itself before any `moleditpy` Python code runs, which is why it must be set as an environment variable rather than a CLI flag. See [Command-Line Options](./Command-Line-Options) for how this combines with `MOLEDITPY_HEADLESS=1` (which additionally suppresses MoleditPy's own blocking error/warning dialogs, so an automated run can't hang waiting for a click).

Note that `QT_QPA_PLATFORM=offscreen` gives you a fully headless process with no visible window at all — this is for automation/testing, not a fix for "the window doesn't show up" on a normal desktop session.

### Log files and debug logging

By default, MoleditPy logs to the console only (`stdout`) at `INFO` level. To persist logs across sessions, open **Settings > Settings... > Other**:

- **Save log to file (~/.moleditpy/moleditpy.log)** — check this to also write logs to `~/.moleditpy/moleditpy.log`. It's a rotating log: capped at 1 MiB per file, keeping 3 backups (`moleditpy.log`, `moleditpy.log.1`, `.2`, `.3`), so it won't grow without bound.
- **Enable DEBUG level logging** — raises the log level from `INFO` to `DEBUG` for much more detail (useful when reporting a bug).

Both settings are read once, at startup, from `~/.moleditpy/settings.json` — toggling them takes effect on the next launch, not immediately.

Every `ERROR`/`CRITICAL`-level log record (including uncaught exceptions) also pops a non-blocking **MoleditPy — Error** dialog with the message and a **Show Details...** traceback, unless: you're running under `MOLEDITPY_HEADLESS=1` (dialogs are disabled entirely), the same error already showed a dialog within the last 10 seconds (deduplicated so a fast-repeating error doesn't spam you), or another modal dialog is already active at that instant.

## See also

- [Command-Line Options](./Command-Line-Options) — `--safe`, `MOLEDITPY_HEADLESS`, `QT_QPA_PLATFORM`
- [Using Plugins](./Using-Plugins) — installing, removing, and safe-mode recovery
- [File Formats and Import/Export](./File-Formats-and-Import-Export) — every format MoleditPy reads and writes
- [Installation for Linux](./Installation-for-Linux) / [Windows](./Installation-for-Windows) / [macOS](./Installation-for-macOS) / [with Docker](./Installation-with-Docker)

## Qt binding warning

If an older environment contains `QT_API=pyqt6`, MoleditPy 5 selects `pyside6` inside its own process before importing Qt adapters. This keeps PyVista and native widgets on the same binding without changing the operating system's persistent environment variables. Update the app if the old binding fallback warning still appears.

## Ubuntu: xcb libraries and display selection

If `libxcb-cursor.so.0` is missing, install its OS package with `sudo apt install libxcb-cursor0`. Other missing `.so` names require their corresponding OS packages too.

For a Wayland-specific display problem, try `QT_QPA_PLATFORM=xcb moleditpy` for that launch only. This still requires X11/XWayland and the xcb libraries. `MESA_GL_VERSION_OVERRIDE` and `MESA_GLSL_VERSION_OVERRIDE` do not add driver capabilities and are not part of the standard launch settings.
