# Shortcut for macOS

[Home](./Home) · [Quick start](./Quick-Start) · [Illustrated tutorial](./Your-First-Molecule) · [日本語](./Shortcut-MacOS-JP)

> **Tip:** As of `moleditpy-installer` v3.0, running `moleditpy-installer` builds and signs a `MoleditPy.app` launcher for you (in `~/Applications`, or `/Applications` with `--system`), including the `.pmeprj` document type/icon and Launch Services registration. It also correctly pairs the launcher with the Python interpreter of its own environment, which the manual Automator method below cannot do automatically. See **[Installation for macOS](./Installation-for-macOS)**. Use the manual steps below only if you want to build the `.app` by hand.

This guide explains how to make a Python app installed with `python -m pip install MoleditPy==5.0.0a1` runnable as a `.app` application on macOS and how to set a custom icon.

-----


## On this page

- [1. Locate the Binary](#1-locate-the-binary)
- [2. Create a New Application in Automator](#2-create-a-new-application-in-automator)
- [3. Configure the Script](#3-configure-the-script)
- [4. Save as an Application](#4-save-as-an-application)
- [5. Move to the Applications Folder](#5-move-to-the-applications-folder)
- [6. Set the Icon](#6-set-the-icon)
- [7. Check Execution Permissions (If Necessary)](#7-check-execution-permissions-if-necessary)
- [8. Done](#8-done)
- [See also](#see-also)
- [Recommended: create launchers with the same Python](#recommended-create-launchers-with-the-same-python)

## 1. Locate the Binary

The executable file (binary) is typically located at a path like this:

```
/Users/<username>/Library/Python/<python_version>/bin/moleditpy
```

-----

## 2. Create a New Application in Automator

1.  **Open Automator**
2.  Select "New Document" → "Application"
3.  From the list on the left, add "Utilities" → "Run Shell Script"

-----

## 3. Configure the Script

Enter the following into the script area:

```bash
#!/bin/bash
/Users/<username>/Library/Python/<python_version>/bin/moleditpy "$@"
```

> **Note:** `"$@"` is used to pass arguments, such as files that are dragged and dropped onto the app icon.

-----

## 4. Save as an Application

1.  From the menu, select "File" → "Save"
2.  Name it `moleditpy.app`
3.  You can temporarily save it to your Desktop or any other location.

-----

## 5. Move to the Applications Folder

After saving, copy the created app to the system's main Applications folder.

### To copy using Finder:

1.  Select `moleditpy.app` in Finder
2.  Press `⌘ + C` to copy
3.  From the Finder menu, click "Go" → "Applications"
4.  Press `⌘ + V` to paste

### To copy using the Terminal:

```bash
sudo cp -R ~/Desktop/moleditpy.app /Applications/
```

> You may be prompted to enter your password when running `sudo`.

-----

## 6. Set the Icon

Location of the icon image:

```
/Users/<username>/Library/Python/<python_version>/lib/python<python_version>/site-packages/moleditpy/assets/icon.png
```

### Steps to set the icon (Copy & Paste method):

1.  Open the `icon.png` file from the path above in Finder.
2.  With the image open in the "Preview" app:
      * Press `⌘ + A` to select all.
      * Press `⌘ + C` to copy.
3.  In Finder, select `moleditpy.app` in the `/Applications` folder and press `⌘ + I` (Get Info).
4.  Click the small icon in the top-left corner (a border will appear) and press `⌘ + V` to paste.

This will change the app's icon.

### Alternative Method: Convert PNG to ICNS format

```bash
# Convert PNG to ICNS
iconutil -c icns /path/to/icon.iconset

# Apply to the app
cp /path/to/icon.icns /Applications/MyTool.app/Contents/Resources/app.icns
```

**Note:** `iconutil` is a standard command on macOS. You can create an `icon.iconset` directory as follows:

```bash
mkdir icon.iconset
cp icon.png icon.iconset/icon_512x512.png
iconutil -c icns icon.iconset
```

-----

## 7. Check Execution Permissions (If Necessary)

If the application fails to launch, run the following command:

```bash
chmod +x /Users/<username>/Library/Python/<python_version>/bin/moleditpy
```

-----

## 8. Done

You can now run the Python app simply by double-clicking `moleditpy.app` located in your `/Applications` folder.

## See also

- [Installation for macOS](./Installation-for-macOS) — the `moleditpy-installer` route that automates all of this
- [Shortcut for Windows](./Shortcut-Windows) / [Linux](./Shortcut-Linux)
- [Keyboard Shortcuts](./Keyboard-Shortcuts)

## Recommended: create launchers with the same Python

Prefer `python -m moleditpy_installer`. The console script `moleditpy-installer` is also valid; the module form also works when the script is absent from PATH. Run these in the Python environment holding MoleditPy.

```bash
python -m moleditpy_installer --check
python -m moleditpy_installer
python -m moleditpy_installer --exe-path "<path-to-moleditpy>"
```

Replace `<path-to-moleditpy>` with the actual executable or Scripts/bin directory; use `--exe-path` only when auto-detection fails. Recreate launchers if the environment moves. Before removing the environment, run `python -m moleditpy_installer --uninstall` to remove its associations.
