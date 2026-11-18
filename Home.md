# MoleditPy Wiki

MoleditPy 5 uses PySide6. Installer 4.x installs the same MoleditPy package on every OS and creates launchers and file associations. Update legacy PyQt6 plugins to their matching PySide6 releases.

[English](./Home) · [日本語](./Home-JP)

Draw molecules in 2D, generate and refine 3D coordinates, and export structures for computational chemistry. New users can start with installation; existing users can follow the illustrated tutorial.

Install MoleditPy and configure its launchers with these two lines. A virtual environment is optional when needed.

```bash
python -m pip install moleditpy-installer
python -m moleditpy_installer
```

| I want to… | Read… |
| --- | --- |
| Install MoleditPy | [Quick start](./Quick-Start) |
| Try a complete workflow | [Your first molecule](./Your-First-Molecule) |
| Edit a geometry and hold a torsion | [3D editing and constraints](./Tips-for-3D-editing) |
| Check a configuration | [R/S and E/Z](./Stereochemistry) |
| Choose an export format | [File formats](./File-Formats-and-Import-Export) |
| Fix a launch or conversion problem | [Troubleshooting](./Troubleshooting-Common-Issues) |

![MoleditPy with a benzene drawing and generated 3D structure](images/tutorial-benzene-3d.png)

*From drawing to 3D using built-in tools. Follow the illustrated tutorial to reproduce this example.*

## Start here

- [Quick start](./Quick-Start)
- [Your first molecule — illustrated](./Your-First-Molecule)
- [Python and pip](./Installing-Python-and-pip)

## Install and launch

- [Windows](./Installation-for-Windows)
- [macOS](./Installation-for-macOS)
- [Linux](./Installation-for-Linux)
- [Docker](./Installation-with-Docker)
- [Windows shortcuts](./Shortcut-Windows)
- [macOS launcher](./Shortcut-MacOS)
- [Linux launcher](./Shortcut-Linux)

## Use the editor

- [User manual](./User-Manual)
- [Keyboard and mouse](./Keyboard-Shortcuts)
- [File formats and export](./File-Formats-and-Import-Export)
- [R/S and E/Z](./Stereochemistry)
- [Command-line options](./Command-Line-Options)

## Build and refine 3D structures

- [2D to 3D conversion](./Tips-for-2D-to-3D-conversion)
- [Measurements, editing, and constraints](./Tips-for-3D-editing)
- [Choose a force field](./Tips-for-force-field-selection-in-3D-optimization)
- [Dummy and ghost atoms](./Tips-for-working-with-Dummy-Atoms)
- [Build a pentavalent carbon](./Building-Pentavalent-Carbon)

## Plugins and help

- [Install and manage plugins](./Using-Plugins)
- [Troubleshooting](./Troubleshooting-Common-Issues)
- [Raspberry Pi launch issues](./Troubleshooting-Launch-Issues-on-Raspberry-Pi)

## Plugins and project resources

- [Plugin Explorer](https://hiroyokoyama.github.io/moleditpy-plugins/explorer/)
- [Plugin wiki](https://github.com/HiroYokoyama/moleditpy-plugins/wiki)
- [Website](https://hiroyokoyama.github.io/python_molecular_editor/)
- [Source and issue tracker](https://github.com/HiroYokoyama/python_molecular_editor)
- [Published manual](https://hiroyokoyama.github.io/python_molecular_editor/manual/manual)
- [Introduction video](https://www.youtube.com/watch?v=ccWn9psgBlM)
- [PySCF Calculator video](https://www.youtube.com/watch?v=Iwm9JFXpXE4)

Author: HiroYokoyama. License: LGPL-3.0-or-later. Plugins are installed separately and are skipped in safe mode.

[Security and plugin trust](./Security-and-Trust)
