# Command-Line Options

[Home](./Home) · [Quick start](./Quick-Start) · [Illustrated tutorial](./Your-First-Molecule) · [日本語](./Command-Line-Options-JP)

This page documents every flag, the positional argument, and the environment variables that change runtime behavior.

```
usage: moleditpy [-h] [--version] [--safe] [--install-plugin PATH]
                 [-r NAME [ARGS] ...] [--list-plugins] [file]
```

-----


## On this page

- [Positional argument](#positional-argument)
- [Flags](#flags)
- [Unrecognized arguments (Qt passthrough)](#unrecognized-arguments-qt-passthrough)
- [Environment variables](#environment-variables)
- [Settings that affect the *next* launch (not CLI flags, but launch-time reads)](#settings-that-affect-the-next-launch-not-cli-flags-but-launch-time-reads)
- [See also](#see-also)

## Positional argument

### `file` (optional)

If given, MoleditPy opens this file immediately after launch, exactly as if you had used the relevant `File ▸ Open`/`Import` action. There is no restriction on extension in the parser itself — what happens depends on what the file actually is; unsupported/corrupt files fail the same way they would from the GUI's open dialog.

```bash
moleditpy molecule.mol
moleditpy project.pmeprj
```

-----

## Flags

### `-h`, `--help`

Prints usage and exits.

### `--version`

Prints `MoleditPy {VERSION}` and exits without opening the GUI.

```bash
moleditpy --version
# MoleditPy <version>
```

### `--safe`

Starts without loading any plugin:

- No file under `~/.moleditpy/plugins/` is discovered or run, so plugin file openers, 3D styles and menu actions are absent.
- `Plugin ▸ Plugin Manager...` shows *"Plugins are disabled (safe mode)."* instead of the plugin table.
- Use this to recover from a crash caused by a broken plugin, or to check whether a problem comes from a plugin.

```bash
moleditpy --safe
```

### `--install-plugin PATH`

Installs a plugin **without opening the GUI**:

1. If `PATH` does not exist, it prints `Error: Plugin path not found: {path}` and exits with status `1`.
2. It prints a summary (name, author, version, description, path, SHA-256) and asks:
   ```
   Do you want to proceed with installation? (y/N):
   ```
   Only `y` proceeds; anything else prints `Installation aborted.` and exits `0`. Name and version cannot be previewed for a `.zip`.
3. On `y`, the file, zip or folder is copied into `~/.moleditpy/plugins/` (see [Using Plugins](./Using-Plugins)). It prints `Success: {msg}` (exit `0`) or `Error: {msg}` (exit `1`).

Because it waits for this answer, it is meant for interactive terminal use (e.g. scripted first-time setup), not for a fully unattended pipeline — there is no `--yes`/`--force` flag to skip the confirmation.

```bash
moleditpy --install-plugin ~/Downloads/my_plugin.py
moleditpy --install-plugin ~/Downloads/some_plugin.zip
moleditpy --install-plugin ~/Downloads/some_plugin_folder/
```

### `-r`, `--run-plugin NAME [ARGS]`

Runs an installed plugin on its own, **without creating `QApplication` or the main window** and without calling the plugin's `initialize()`. A package plugin behaves like `python -m NAME ARGS`; a single-file plugin like `python NAME.py ARGS`.

- Only an **enabled package plugin with a `__main__.py`**, or (5.3.2+) an **enabled single-file plugin with a top-level `if __name__ == "__main__":` block**, can be run. `NAME` is the folder name, or the file name without `.py`; plugins inside category folders are found too.
- Everything after `NAME` goes to the plugin unchanged, options included — `moleditpy -r job_server serve --config x.json` hands `serve --config x.json` to the plugin, not to MoleditPy.
- The plugin's `sys.exit(code)` becomes MoleditPy's exit status. An unknown name, two plugins sharing one name, or a missing `NAME` print an error and exit `2`.
- `--safe` loads no plugins, so `--safe --run-plugin` is an error (exit `2`).
- The working directory is not changed, so relative file arguments resolve from where you ran the command.
- No startup banner is printed, so the plugin's output can be piped to another program (`moleditpy -r job_server status | jq`).

```bash
moleditpy -r job_server gui          # the Job Server window
moleditpy -r job_server serve        # the Job Server daemon
moleditpy -r job_manager -m          # the Job Manager's Host Monitor
```

### `--list-plugins`

Prints the startup banner, the plugin folder and every installed plugin — package or single file, enabled or not — with its name, `PLUGIN_NAME`, `PLUGIN_VERSION` and location. Metadata is read without importing the plugin, so this also works with `--safe`. Plugins `--run-plugin` can start are marked `[run]`, disabled ones `[disabled]`:

```
Plugin folder: /home/me/.moleditpy/plugins
(run: can be started with --run-plugin NAME)

  hello                        [disabled]       Hello 0.1  (hello.py)
  job_server                   [run]            Job Server 1.4.0  (Utility/job_server)
```

Both flags require MoleditPy 5.3 or later.

-----

## Unrecognized arguments (Qt passthrough)

Arguments MoleditPy does not recognise, such as Qt's own flags (`-platform offscreen`, `-style`, `-geometry`), are passed on to Qt. You can combine them with MoleditPy's flags:

```bash
moleditpy --safe -platform offscreen
```

-----

## Environment variables

Set them in the shell before launching.

### `MOLEDITPY_HEADLESS`

If set (to any non-empty value), MoleditPy does not open blocking dialogs: error pop-ups and file-load warnings are skipped, and load errors appear only in the status bar. Use it for automated or headless runs, which would otherwise wait for a click. It changes behaviour after launch, not startup flags.

### `QT_QPA_PLATFORM`

Not read by MoleditPy's own code — this is a **Qt/PySide6 environment variable** consumed by the Qt platform-abstraction layer itself, before any Python `moleditpy` code runs. Setting it to `offscreen` makes Qt render without an actual display/X server/compositor, which is what lets MoleditPy start at all on a headless CI runner or an SSH session with no `DISPLAY`. Without a real display and without this variable, Qt fails to initialize with a platform-plugin error (see [Troubleshooting Common Issues](./Troubleshooting-Common-Issues)).

```bash
MOLEDITPY_HEADLESS=1 QT_QPA_PLATFORM=offscreen moleditpy --safe
```

-----

## Settings that affect the *next* launch (not CLI flags, but launch-time reads)

Two keys in `~/.moleditpy/settings.json` are read before the window opens. They are normally set from `Settings ▸ Settings... ▸ Other`:

| Key | Effect at startup |
| :--- | :--- |
| `log_to_file` (bool, default `False`) | If `true`, logs are also written to `~/.moleditpy/moleditpy.log` (1 MiB per file, 3 backups kept). |
| `log_level_debug` (bool, default `False`) | If `true`, the log level is `DEBUG` instead of `INFO`. |

If the file is missing or not valid JSON, both default to `False`.

-----

## See also

- [Troubleshooting Common Issues](./Troubleshooting-Common-Issues) — what to do when `QT_QPA_PLATFORM`/OpenGL/plugin-loading goes wrong
- [Using Plugins](./Using-Plugins) — the full plugin install/uninstall/safe-mode picture beyond `--install-plugin`
