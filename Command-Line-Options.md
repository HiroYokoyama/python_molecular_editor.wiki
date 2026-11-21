# Command-Line Options

[Home](./Home) · [Quick start](./Quick-Start) · [Illustrated tutorial](./Your-First-Molecule) · [日本語](./Command-Line-Options-JP)

MoleditPy's CLI is defined with `argparse` in `main.py` (`prog="moleditpy"`). This page documents every flag, the positional argument, and the environment variables that change runtime behavior.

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

> `nargs="?", default=None` — "File to open on startup"

If given, MoleditPy opens this file immediately after launch, exactly as if you had used the relevant `File ▸ Open`/`Import` action. There is no restriction on extension in the parser itself — what happens depends on what the file actually is; unsupported/corrupt files fail the same way they would from the GUI's open dialog.

```bash
moleditpy molecule.mol
moleditpy project.pmeprj
```

-----

## Flags

### `-h`, `--help`

Standard argparse help text; prints usage and exits.

### `--version`

`action="version"` — prints `MoleditPy {VERSION}` on every platform and exits before creating the GUI. `VERSION` comes from `moleditpy/src/moleditpy/utils/constants.py`.

```bash
moleditpy --version
# MoleditPy <version>
```

### `--safe`

> `action="store_true", default=False` — "Start in safe mode: skip loading all plugins"

Passed through to `MainWindow(initial_file=..., safe_mode=True)`. In `ui/main_window_init.py`, safe mode sets `self.host.plugin_manager = None` entirely (the `PluginManager` is never constructed) and logs `"Safe mode: plugins disabled."`. Consequences:

- No plugin `.py` files under `~/.moleditpy/plugins/` are discovered, loaded, or `initialize()`d — including plugins that provide file openers, 3D styles, or menu actions.
- Opening `Plugin ▸ Plugin Manager...` shows an informational dialog — *"Plugins are disabled (safe mode)."* — instead of the plugin table, since there is no `PluginManager` instance to browse.
- Use this to recover from a crash caused by a broken/incompatible plugin, or to rule plugins in/out when debugging a problem.

```bash
moleditpy --safe
```

### `--install-plugin PATH`

> `metavar="PATH"` — "Install a plugin from a .py file, .zip, or folder (Headless)"

Installs a plugin **without launching the GUI at all** — this is a separate headless code path in `main()`, executed and exited before `QApplication` is created:

1. Resolves `PATH` to an absolute path; if it doesn't exist, prints `Error: Plugin path not found: {path}` and exits with status `1`.
2. Computes the plugin's SHA-256 (`PluginManager.compute_sha256`) — for a `.py` file or `.zip`, the hash of the file itself; for a folder, a hash derived from its contents.
3. If the path is a folder containing an `__init__.py`, metadata is read from that `__init__.py` (`PLUGIN_NAME`, `PLUGIN_AUTHOR`, `PLUGIN_VERSION`, `PLUGIN_DESCRIPTION` constants, see `get_plugin_info_safe`); for a bare `.py` file the same constants are read directly; for a `.zip` no metadata preview is available before install.
4. Prints a confirmation summary (name, author, version, description, path, SHA-256) and prompts interactively:
   ```
   Do you want to proceed with installation? (y/N):
   ```
   Only a literal `y` proceeds; anything else (including Enter) prints `Installation aborted.` and exits `0`.
5. On `y`, calls `PluginManager.install_plugin(path)`, which copies the file/zip/folder into `~/.moleditpy/plugins/` (see [Using Plugins](./Using-Plugins) for what "install" means in more detail). Prints `Success: {msg}` and exits `0`, or `Error: {msg}` and exits `1`.

Because this path calls `input()`, it is meant for interactive terminal use (e.g. scripted first-time setup), not for a fully unattended pipeline — there is no `--yes`/`--force` flag to skip the confirmation.

```bash
moleditpy --install-plugin ~/Downloads/my_plugin.py
moleditpy --install-plugin ~/Downloads/some_plugin.zip
moleditpy --install-plugin ~/Downloads/some_plugin_folder/
```

### `-r`, `--run-plugin NAME [ARGS]`

> `nargs=argparse.REMAINDER, metavar="NAME [ARGS]"` — "Run a plugin's command line without opening the editor"

Runs an installed plugin on its own, **without creating `QApplication` or the main window** and without calling the plugin's `initialize()`. For a package plugin it behaves like `python -m NAME ARGS` with the plugin's parent folder on `sys.path` (`runpy.run_module(NAME, run_name="__main__")`); for a single-file plugin, like `python NAME.py ARGS` (`runpy.run_path`, with `sys.argv[0]` the file's path and its folder on `sys.path`):

- Only an **enabled package plugin with a `__main__.py`**, or (5.3.2+) an **enabled single-file plugin with a top-level `if __name__ == "__main__":` block**, can be run. `NAME` is the folder name, or the file name without `.py`; plugins inside category folders are found too. The guard is found by parsing the file, without running it.
- Everything after `NAME` goes to the plugin unchanged, options included — `moleditpy -r job_server serve --config x.json` hands `serve --config x.json` to the plugin, not to MoleditPy.
- The plugin's `sys.exit(code)` becomes MoleditPy's exit status. An unknown name, two plugins sharing one name, or a missing `NAME` print an error and exit `2`.
- `--safe` loads no plugins, so `--safe --run-plugin` is an error (exit `2`).
- The working directory is not changed: only `sys.path` gets the plugin's parent folder, so relative file arguments resolve from where the command was run.
- No startup banner is printed, so the plugin's output can be piped to another program (`moleditpy -r job_server status | jq`).

```bash
moleditpy -r job_server gui          # the Job Server window
moleditpy -r job_server serve        # the Job Server daemon
moleditpy -r job_manager -m          # the Job Manager's Host Monitor
```

### `--list-plugins`

> `action="store_true"` — "List the installed plugins, marking those --run-plugin can run, then exit"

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

The parser calls `parser.parse_known_args()`, not `parse_args()`, specifically so that **Qt's own command-line flags** (e.g. `-platform offscreen`, `-style`, `-geometry`) pass straight through to `QApplication` untouched — anything argparse doesn't recognize is forwarded as `remaining` and appended to `sys.argv` when constructing `QApplication([sys.argv[0]] + remaining)`. This means you can combine MoleditPy's own flags with Qt's:

```bash
moleditpy --safe -platform offscreen
```

-----

## Environment variables

These are read directly via `os.environ`, not via argparse — set them in the shell before launching.

### `MOLEDITPY_HEADLESS`

Checked in two places:

- `main.py: setup_logging()` — if **set** (any truthy string), the GUI error-dialog handler (`_ErrorDialogHandler`, which pops a `QMessageBox` for every ERROR/CRITICAL log record) is **not** installed. This exists because a blocking modal dialog would hang an automated/headless run waiting for a click that will never come.
- `ui/io_logic.py: _report_load_error()` — if **set**, load-error dialogs (`QMessageBox.warning`) are skipped; only the status-bar message is shown. Without it, a failed file load in a headless environment would otherwise try to pop a modal warning box.

This is how MoleditPy's own test suite runs (see the main-app `CLAUDE.md`): `MOLEDITPY_HEADLESS=1 QT_QPA_PLATFORM=offscreen python tests/run_all_tests.py ...`. It is not read by `main.py`'s CLI parsing at all — it changes *behavior after launch*, not startup flags.

### `QT_QPA_PLATFORM`

Not read by MoleditPy's own code — this is a **Qt/PySide6 environment variable** consumed by the Qt platform-abstraction layer itself, before any Python `moleditpy` code runs. Setting it to `offscreen` makes Qt render without an actual display/X server/compositor, which is what lets MoleditPy start at all on a headless CI runner or an SSH session with no `DISPLAY`. Without a real display and without this variable, Qt fails to initialize with a platform-plugin error (see [Troubleshooting Common Issues](./Troubleshooting-Common-Issues)).

```bash
MOLEDITPY_HEADLESS=1 QT_QPA_PLATFORM=offscreen moleditpy --safe
```

-----

## Settings that affect the *next* launch (not CLI flags, but launch-time reads)

`main.py` reads `~/.moleditpy/settings.json` **before** Qt/logging is configured (`_read_startup_log_settings()`), specifically for two keys that are otherwise set from `Settings ▸ Settings... ▸ Other`:

| Key | Effect at startup |
| :--- | :--- |
| `log_to_file` (bool, default `False`) | If `true`, a `RotatingFileHandler` is attached writing to `~/.moleditpy/moleditpy.log` (1 MiB per file, 3 backups kept). |
| `log_level_debug` (bool, default `False`) | If `true`, the root logger level is `DEBUG` instead of `INFO`. |

These aren't CLI flags — you can't set them with `--log-to-file` — but they behave like startup configuration since they're read from disk before the window opens, and any parse failure (missing file, malformed JSON) silently falls back to `(False, False)`.

-----

## See also

- [Troubleshooting Common Issues](./Troubleshooting-Common-Issues) — what to do when `QT_QPA_PLATFORM`/OpenGL/plugin-loading goes wrong
- [Using Plugins](./Using-Plugins) — the full plugin install/uninstall/safe-mode picture beyond `--install-plugin`
