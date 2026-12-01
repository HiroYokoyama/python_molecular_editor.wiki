# Using Plugins

[Home](./Home) · [Quick start](./Quick-Start) · [Illustrated tutorial](./Your-First-Molecule) · [日本語](./Using-Plugins-JP)

MoleditPy 5 GUI plugins must use PySide6. PyQt6/PyQt5/PySide2 plugins cannot load into the host. The core is LGPL-3.0-or-later; independently developed plugins may choose their own licenses. Each plugin carries its own license; historical releases retain their original terms. See the [core licensing policy](https://github.com/HiroYokoyama/python_molecular_editor/blob/main/LICENSING.md).

This page is for **end users** who want to install, manage, and use MoleditPy plugins. If you want to *write* a plugin, see `docs/PLUGIN_DEVELOPMENT_MANUAL_V5.md` in the main app repository instead — this page deliberately does not duplicate the plugin-authoring API.

-----


## On this page

- [1. What a plugin is](#1-what-a-plugin-is)
- [2. Where plugins live](#2-where-plugins-live)
- [3. The Plugin Manager (Plugin ▸ Plugin Manager...)](#3-the-plugin-manager-plugin--plugin-manager)
- [4. Installing plugins another way: --install-plugin](#4-installing-plugins-another-way---install-plugin)
- [5. Safe Mode — recovering from a broken plugin](#5-safe-mode--recovering-from-a-broken-plugin)
- [6. Disabling and removing a plugin](#6-disabling-and-removing-a-plugin)
- [7. The official plugin collection](#7-the-official-plugin-collection)
- [8. A note on trust](#8-a-note-on-trust)
- [9. See also](#9-see-also)

## 1. What a plugin is

A MoleditPy plugin is a single Python file (or a small folder/zip package) placed in your personal plugin directory. On load, MoleditPy executes it and, depending on which entry point it defines, the plugin can add menu items, export/analysis actions, file openers for new extensions, 3D rendering styles, toolbar buttons, or run automatically on startup. Plugins have full access to the running application (the current molecule, the 2D scene, the 3D viewer) — there is no sandboxing, so only install plugins from sources you trust (see [Safe Mode](#5-safe-mode--recovering-from-a-broken-plugin) below for how to recover if one misbehaves).

-----

## 2. Where plugins live

Your plugin folder is:

- **Windows:** `C:\Users\<you>\.moleditpy\plugins\`
- **macOS/Linux:** `~/.moleditpy/plugins/`

(`plugins/plugin_manager.py`: `self.plugin_dir = os.path.join(os.path.expanduser("~"), ".moleditpy", "plugins")`.) The folder is created automatically the first time it's needed. Each plugin is either:

- a single `.py` file directly inside `plugins/`, or
- a subfolder containing an `__init__.py` (a "package" plugin — several of the larger official plugins, e.g. ORCA Result Analyzer, ship this way), or
- initially a `.zip` that gets extracted into a subfolder on install.

-----

## 3. The Plugin Manager (`Plugin ▸ Plugin Manager...`)

Every plugin action starts from the **Plugin** menu in the main window. `Plugin ▸ Plugin Manager...` opens a dialog listing every discovered plugin in a table: **Enabled**, **Status**, **Name**, **Version**, **Author**, **Location** (path relative to your plugin folder), **Description**.

- **Search Box** — filter plugins in real time by name, author, location, status, or description.
- **Enabled Column Checkbox** — each row has a dedicated checkbox in the **Enabled** column (enabled by default). Unchecking a plugin disables it so it is not loaded or executed, keeping it visible in the manager. Preferences are saved to `~/.moleditpy/disabled_plugins.json` and applied automatically when closing the dialog or on next launch.
- **Changes apply on close** (5.3.3+) — installs, removals and enable/disable changes made in the dialog are applied together when it closes, like the Plugin Installer. The reload runs once, and only if something actually changed: closing the dialog without changes does not re-run every plugin's `initialize()`. A plugin you remove stays loaded until the dialog closes.
- **Status** is color-coded: green **Loaded** (working normally), gray **Disabled** (unchecked/disabled), gray **No Entry Point** (the file has none of `initialize()`/`run()`/`autorun()` — nothing happened), gray **Pending** (installed in this dialog, loaded when it closes; 5.3.3+), or red **Error (Init): ...** / **Error (Autorun): ...** (the plugin raised an exception while starting up; the message is shown right there in the table, and the same exception is logged — see [Troubleshooting](./Troubleshooting-Common-Issues) for where to find full detail).
- **Reload Plugins** — re-scans the plugin folder and re-executes everything from scratch immediately, without restarting MoleditPy or closing the dialog. Use this after manually editing or dropping in a plugin file.
- **Open Plugin Folder** — opens `~/.moleditpy/plugins/` in your OS file browser.
- **Remove Plugin** — select a row and click this to delete that plugin's file (or, for a package plugin, its entire folder) after a confirmation prompt. This is permanent.
- **Explore Plugins Online** — opens the official [Plugin Explorer](https://hiroyokoyama.github.io/moleditpy-plugins/explorer/) in your browser, where you can browse the full catalogue and download `.py`/`.zip` files to install manually.
- Double-clicking a row shows the plugin's full metadata (name/version/author/status/location/description) in a message box.

### Installing by drag-and-drop

The Plugin Manager window itself accepts drag-and-drop: drop a `.py` file, a `.zip` archive, or a folder (or its `__init__.py`) onto the window, confirm the name/author/version/description/SHA-256 shown in the prompt, and it's copied into your plugin folder. It appears in the table as **Pending** right away — also when it replaces a plugin that is already loaded — and is loaded when the dialog closes (or on **Reload Plugins**).

-----

## 4. Installing plugins another way: `--install-plugin`

You can also install a plugin from the command line without opening the GUI at all:

```bash
moleditpy --install-plugin path/to/plugin.py
moleditpy --install-plugin path/to/plugin.zip
moleditpy --install-plugin path/to/plugin_folder/
```

This prints the same name/author/version/description/SHA-256 summary and asks for a `y` confirmation in the terminal before copying the file(s) into `~/.moleditpy/plugins/`. See [Command-Line Options](./Command-Line-Options) for the full flag reference.

### Running a plugin from the command line (MoleditPy 5.3+)

Some plugins can also run on their own, without opening the editor — for example the Job Server daemon or the Job Manager monitor:

```bash
moleditpy --list-plugins             # every installed plugin; [run] marks the runnable ones
moleditpy -r job_server serve        # run one; everything after its name goes to the plugin
```

A plugin supports this when it is a folder plugin that ships a `__main__.py`, or (5.3.2+) a single-file plugin with a top-level `if __name__ == "__main__":` block. See [Command-Line Options](./Command-Line-Options#-r---run-plugin-name-args) for the details.

-----

## 5. Safe Mode — recovering from a broken plugin

If a plugin crashes MoleditPy on startup, or you just want to rule plugins in or out while debugging, launch with:

```bash
moleditpy --safe
```

This skips plugin discovery entirely — `plugin_manager` is left `None`, so no plugin file is even read. `Plugin ▸ Plugin Manager...` in this mode shows only an informational message ("Plugins are disabled (safe mode)") instead of the plugin table. Once you've identified and removed/fixed the offending plugin, launch normally again.

-----

## 6. Disabling and removing a plugin

For a temporary change, uncheck **Enabled** in **Plugin > Plugin Manager...**. This keeps the files and saves the preference in `~/.moleditpy/disabled_plugins.json`. Close the dialog to apply it; the plugin is unloaded at that point. Check the box again to re-enable the plugin.

To remove it permanently, select its row and use **Remove Plugin**. After confirmation, the file/folder is deleted. For diagnosis, disabling first gives you an easier way to reverse the change.

The manager is unavailable in safe mode. If normal startup is impossible, close the app, temporarily move a suspected plugin outside the plugin folder, and try normal startup again.

-----

## 7. The official plugin collection

MoleditPy's official plugins live in a separate repository, [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins), whose `REGISTRY/plugins.json` file is the authoritative index the Plugin Explorer and Plugin Installer plugin both read. Each registry entry records the plugin's id, display name, current version, author, one-line description, tag(s), Python-package dependencies, a `downloadUrl` (either a raw file inside the `moleditpy-plugins` repo, or a release asset on the plugin's own standalone repository for larger plugins), `supported_python_version`, and `supported_os`.

Two ways to get plugins from this collection:

1. **Plugin Explorer (browser)** — <https://hiroyokoyama.github.io/moleditpy-plugins/explorer/>, reachable directly from the Plugin Manager's **Explore Plugins Online** button. Browse by tag/description, download the `.py`/`.zip`, then drag it onto the Plugin Manager window or use `--install-plugin`.
2. **Plugin Installer plugin** — itself one of the official plugins (see the [plugins wiki](https://github.com/HiroYokoyama/moleditpy-plugins/wiki)); once installed, `Plugin ▸ Plugin Installer...` lets you check for updates and install/update plugins **from inside MoleditPy**, without leaving the app. It fetches the same `plugins.json` registry, compares your installed versions, verifies every download's SHA-256 against the registry before installing to confirm that the file is unchanged from the reviewed version (a mismatch hard-blocks the install), and only ever fetches over `http`/`https`.

For the full list of official plugins — what each one does, where it appears in the menus, and its requirements — see the [moleditpy-plugins wiki](https://github.com/HiroYokoyama/moleditpy-plugins/wiki).

-----

## 8. A note on trust

Plugins run with the same privileges as MoleditPy itself and have no sandboxing — a plugin can read/write files, make network requests, or (in the extreme case of something like the Python Console plugin) execute arbitrary code you type. Only install plugins from sources you trust: the official collection above, or a plugin repository/author you've independently vetted. If you ever need to rule plugins out while diagnosing a problem, `--safe` mode (§5) is the fastest way to confirm whether an issue is plugin-related.

-----

## 9. Plugin licenses

MoleditPy 5 uses LGPL-3.0-or-later. Independently developed plugins using its documented API may choose their own license, including proprietary licenses. This permission does not relicense copied host code or third-party libraries, models, or data.

Read each plugin's own license and dependency notices. The maintained official plugins are being migrated individually where their source and dependency terms permit it; collection exceptions and historical versions retain their existing terms. An LGPL distribution includes both `LICENSE` and `COPYING`, with `LICENSING.md` explaining its scope. See the main application's [licensing policy](https://github.com/HiroYokoyama/python_molecular_editor/blob/main/LICENSING.md).

-----

## 10. See also

- [What You Can Do with Plugins](https://github.com/HiroYokoyama/moleditpy-plugins/wiki/What-You-Can-Do-with-Plugins) — typical use cases and complete problem-solution guide for official plugins
- [moleditpy-plugins wiki](https://github.com/HiroYokoyama/moleditpy-plugins/wiki) — full catalogue of every official plugin
- [Command-Line Options](./Command-Line-Options) — `--safe` and `--install-plugin` in full
- [Troubleshooting Common Issues](./Troubleshooting-Common-Issues) — diagnosing a plugin that fails to load
- `docs/PLUGIN_DEVELOPMENT_MANUAL_V5.md` (main app repo) — for plugin authors

[Security and plugin trust](./Security-and-Trust)
