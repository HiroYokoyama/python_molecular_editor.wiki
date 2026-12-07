# MoleditPy user manual

For a first session, follow the [illustrated tutorial](https://github.com/HiroYokoyama/python_molecular_editor/wiki/Your-First-Molecule) and [Quick start](https://github.com/HiroYokoyama/python_molecular_editor/wiki/Quick-Start). Prefer `python -m moleditpy_installer`; `moleditpy-installer` is also supported, but the module form selects the intended Python and avoids console-script PATH problems. Install with the same environment’s `python -m pip`.


[Home](./Home) · [Quick start](./Quick-Start) · [Illustrated tutorial](./Your-First-Molecule) · [日本語](./User-Manual-JP)

This is the complete reference for MoleditPy's features, mirroring the structure of the published manual in the main app repository (`manual/manual.md`). It is for anyone using the application, from first launch through advanced 3D editing.

## Table of contents

- [1. Introduction](#1-introduction)
- [2. Installation and launch](#2-installation-and-launch)
- [3. Screen layout](#3-screen-layout)
- [4. Basic operations (2D edit view)](#4-basic-operations-2d-edit-view)
  - [4.1. Selecting a drawing mode](#41-selecting-a-drawing-mode)
  - [4.2. Atom and bond operations](#42-atom-and-bond-operations)
  - [4.3. Using templates](#43-using-templates)
  - [4.4. Undo/redo](#44-undoredo)
  - [4.5. Copy/cut/paste](#45-copycutpaste)
  - [4.6. Other edit/view functions](#46-other-editview-functions)
- [5. 3D functions](#5-3d-functions)
  - [5.1. 2D to 3D conversion](#51-2d-to-3d-conversion)
  - [5.2. 3D structure optimization](#52-3d-structure-optimization)
  - [5.3. Changing 3D display style](#53-changing-3d-display-style)
  - [5.4. 3D view operations](#54-3d-view-operations)
  - [5.5. 3D measurement function ("3D Select" mode)](#55-3d-measurement-function-3d-select-mode)
  - [5.6. 3D editing function ("3D Drag" mode / Alt key)](#56-3d-editing-function-3d-drag-mode--alt-key)
  - [5.7. Other 3D editing functions (menu 3D Edit)](#57-other-3d-editing-functions-menu-3d-edit)
  - [5.8. Constrained optimization](#58-constrained-optimization)
  - [5.9. Displaying atom information](#59-displaying-atom-information)
- [6. File operations](#6-file-operations)
  - [6.1. Project files (.pmeprj)](#61-project-files-pmeprj)
  - [6.2. Import](#62-import)
  - [6.3. Export](#63-export)
- [7. Molecular analysis](#7-molecular-analysis)
- [8. Settings](#8-settings)
- [9. Plugin system](#9-plugin-system)
  - [9.1. Plugin management](#91-plugin-management)
  - [9.2. Installing plugins](#92-installing-plugins)
  - [9.3. Finding plugins](#93-finding-plugins)
- [10. Keyboard shortcuts](#10-keyboard-shortcuts)
- [11. Version / license](#11-version--license)

## 1. Introduction

MoleditPy is a molecular editing application written in Python. Through an intuitive interface, it lets you draw and edit molecular structures in 2D, and generate, display, and edit 3D structures.

**Main features:**

- **2D molecular editing** — add, delete, or modify atoms and bonds; create structures using templates, including your own saved user templates.
- **3D structure generation** — generate coordinates with RDKit or Direct mode and optimize with RDKit or separately installed optimizer plugins.
- **3D molecular display** — Ball & Stick, CPK (space-filling), Wireframe, and Stick styles.
- **File operations** — save and load projects in a proprietary format (`.pmeprj`). Import/export standard chemical file formats (MOL, SDF, XYZ) and SMILES/InChI strings, suitable as input for DFT calculation software. Export as images (PNG/SVG) or 3D models (STL, OBJ) for 3D printing. See [File Formats and Import/Export](./File-Formats-and-Import-Export) for the full reference.
- **Molecular analysis** — SMILES, InChI, molecular formula, molecular weight, LogP, TPSA, and more.
- **3D measurement** — distances, angles, and dihedral angles in the 3D view.
- **3D editing** — translate the whole molecule, planarize selected atoms, align to specific axes, adjust bond lengths/angles/dihedral angles, and create mirror images.
- **Customization** — 2D and 3D display settings such as background color, lighting, and display styles.
- **Plugin system** — extend functionality with Python scripts placed in `~/.moleditpy/plugins`, added to the **Plugin** menu. See [Using Plugins](./Using-Plugins).

![MoleditPy main window](https://raw.githubusercontent.com/HiroYokoyama/python_molecular_editor/main/manual/img/main.png)

## 2. Installation and launch

MoleditPy 5 uses the same `moleditpy` package on Windows, macOS, and Linux. It supports Python 3.9–3.15 and uses PySide6-Essentials. Open Babel is not a core dependency or bundled library. For an existing Linux installation, remove `moleditpy-linux` and `openbabel-wheel` before installing the unified package. Core conversion uses RDKit with Direct fallback; additional optimizer engines require separate plugins. The installer helper creates shortcuts and file associations; it does not bundle the application.


Install MoleditPy and configure its launchers on every OS:

```bash
python -m pip install moleditpy-installer
python -m moleditpy_installer
```

See the per-OS guides for full details and alternatives (Conda-based install, Docker):

- [Installation for Windows](./Installation-for-Windows)
- [Installation for macOS](./Installation-for-macOS)
- [Installation for Linux](./Installation-for-Linux)
- [Installation with Docker](./Installation-with-Docker)

**Launch:**

```bash
moleditpy
```

The first launch may take some time while libraries like RDKit are initialized; see [Troubleshooting Common Issues](./Troubleshooting-Common-Issues#first-launch-is-slow).

**Command-line options:**

| Option | Description |
| --- | --- |
| `moleditpy [file]` | Open the specified file on startup |
| `moleditpy --version` | Print the version number and exit |
| `moleditpy --safe` | Start in safe mode: all plugins are skipped on launch. Use this if a plugin is causing a crash or preventing startup |
| `moleditpy --install-plugin PATH` | Install a plugin from a `.py`, `.zip`, or folder in headless mode (requires manual confirmation) |
| `moleditpy --run-plugin NAME [ARGS]` (`-r`) | Run an installed plugin on its own, without opening the editor; everything after `NAME` goes to the plugin. Only folder plugins with a `__main__.py` (5.3+) and single-file plugins with a top-level `if __name__ == "__main__":` block (5.3.2+) can be run |
| `moleditpy --list-plugins` | List every installed plugin with its name, version and folder; `[run]` marks those `--run-plugin` can start, `[disabled]` the disabled ones. Works in safe mode too (5.3+) |

See [Command-Line Options](./Command-Line-Options) for the complete reference, including environment variables.

## 3. Screen layout

The MoleditPy main window is primarily composed of the following elements:

1. **Menu bar** — file operations, editing, viewing, analysis, 3D editing, plugins, settings, and help.
2. **Main toolbar** — atom/bond drawing modes, charge/radical buttons, 3D display style selector.
3. **Template toolbar** — buttons for selecting templates such as ring structures.
4. **2D edit view** — the main canvas for drawing and editing molecular structures with the mouse.
5. **3D view** — displays the 3D structure of the generated or loaded molecule; rotate/zoom/pan with the mouse. 3D measurement and editing are also performed here.
6. **Splitter** — the boundary between the 2D and 3D views. Drag it to resize either view, or use **View > Panel Layout** (`Ctrl+1`/`2`/`3`) to switch preset ratios, or `Ctrl+H` to hide the 2D panel entirely.
7. **Status bar** — current operating mode, messages, and the molecular formula/atom count.

## 4. Basic operations (2D edit view)

In the 2D edit view, you create and edit molecular structures using the mouse, toolbar, and keyboard shortcuts.

### 4.1. Selecting a drawing mode

Select a drawing mode by clicking a button on the main toolbar or pressing the corresponding keyboard shortcut.

- **Select** (`Space`) — select and move atoms or bonds.
- **Atom buttons** (`C`, `H`, `N`, `O`, etc.) — add the corresponding element. Click to place an atom; drag to add an atom and a bond.
- **Bond buttons** (single bond, double bond, etc.) — add or change a bond type. Drag between atoms to create a bond; click an existing bond to change its type.
- **Charge buttons** (`+`/`-`) — increase or decrease the charge on an atom by clicking it; right-click to reset to 0.
- **Radical button** — toggle the number of radical electrons on an atom (0 → 1 → 2 → 0) by clicking it; right-click to reset to 0.
- **Template buttons** (benzene ring, etc.) — add a template structure by clicking the canvas; can snap to and merge with existing atoms or bonds.
- **Alkyl chain button** (`-(-)n-` icon, at the end of the template toolbar) — drag to draw a zigzag carbon chain of any length.

### 4.2. Atom and bond operations

- **Adding an atom** — select the element button (e.g. `C`), then click anywhere on the canvas.
- **Adding a bond** — select the bond button, then press on Atom A, drag to Atom B, and release to bond them. Dragging from empty space onto an atom, or from an atom into empty space, creates a new carbon atom bonded to the existing one.
- **Selecting atoms/bonds** — in **Select** mode, click an item (`Shift`+click for multiple), or drag over empty canvas for a rectangular selection.
- **Moving** — in **Select** mode, drag the selected atom or bond; connected bonds follow.
- **Deleting** — right-click an atom/bond in **Select** mode or any drawing mode (except template, charge, radical, or R/S), or select items and press `Delete`/`Backspace`.
- **Changing an element** — select the target element button and click an existing atom, or hover over an atom and press its shortcut key (e.g. `N`). In Carbon (`C`) mode, clicking an existing carbon instead adds a new carbon with a single bond, the same as hovering over it and pressing `1`.
- **Changing bond order** — select the target bond-type button and click an existing bond, or select a bond and press its shortcut key (e.g. `2` for double).
- **Setting stereo bonds (wedge/dash)** — select the Wedge or Dash button and click a single bond; click again to reverse direction. Or select a bond and press `W`/`D`.
- **R/S configuration of stereocenters** — select **Toggle R/S** (between Dash and E/Z) and click a stereocenter atom to cycle R → S → unspecified (right-click removes the label), or hover the atom and press `R`. The label, shown as "(R)"/"(S)" next to the atom, takes priority over the wedges and hashes at that atom: 3D conversion, the stereo check and MOL export all use it. Existing wedges/hashes that read the other way are redrawn to match; an atom drawn with plain bonds keeps them. Labels are saved in project files; atoms that are not stereocenters cannot be labelled.
- **E/Z configuration of double bonds** — select **Toggle E/Z** and click a double bond to cycle Z → E → unspecified, or hover the bond and press `Z`/`E`.

### 4.3. Using templates

- **Standard templates** — click a template-toolbar button (benzene ring, cyclohexane ring, etc.), then click the canvas to place it. Clicking an existing atom or bond merges the structures. Snapping distance and fusing settings are adjustable in **Settings**. Hold `Alt` to temporarily bypass atom fusing.
- **Alkyl chain** — click the `-(-)n-` button on the template toolbar, then drag on the canvas. Every bond keeps the standard 2D bond length and the chain axis snaps to 15° steps, so the drag distance decides the chain length and the drag direction decides its orientation; the zigzag bends toward whichever side of the axis the cursor is on. The number of carbon atoms that will be added (`n = ...`) is shown next to the cursor while dragging, and the chain is only created on release. Starting the drag on an existing atom extends that atom instead of duplicating it — the reused atom is not counted in `n`. Releasing on or near an existing atom joins the chain to it, using the same bond snapping distance as ordinary bond drawing (adjustable in **Settings**). Only the final bond takes up the slack, coming out a little longer or shorter so that every other bond keeps its exact length.
- **User templates** — click **USER** on the template toolbar, or use **File > Save 2D as Template...**, to save the current structure as a template. Clicking **USER** opens the user template dialog; click a template to enter its placement mode, then click the canvas. The dialog stays open so you can place several templates in a row.
- **A user template's first atom is its attachment point** — clicking empty space centres the template on the cursor, but clicking an existing atom lands the template's *first* atom on that atom and merges the two. The existing atom is **overwritten** with the first atom's element, charge and radical, so a template that starts with `N⁺` turns the clicked carbon into `N⁺`. The first atom is whichever atom was drawn first in the structure you saved, so draw the intended attachment atom first when creating a template. The placement preview marks it with a **pale blue circle**.

![Template placement](https://raw.githubusercontent.com/HiroYokoyama/python_molecular_editor/main/manual/img/template.png)

### 4.4. Undo/redo

Use **Edit > Undo** (`Ctrl+Z`) and **Edit > Redo** (`Ctrl+Y` on Windows, `Ctrl+Shift+Z` on macOS/Linux). The undo/redo stack works by serializing the full application state (2D + 3D + constraints) at each step.

### 4.5. Copy/cut/paste

In **Select** mode, select atoms or bonds and use **Edit > Copy** (`Ctrl+C`) or **Edit > Cut** (`Ctrl+X`). **Edit > Paste** (`Ctrl+V`) pastes the clipboard contents at the cursor position. This is internal copy/paste within MoleditPy only.

### 4.6. Other edit/view functions

- **Clean Up 2D** — click the **Clean Up 2D** button at bottom left, or press `Ctrl+J`, to re-layout the 2D structure with RDKit's `Compute2DCoords`. The algorithm and its options are configurable in the **2D Cleanup** settings tab.
- **Rotate 2D...** — **Edit > Rotate 2D...** (`Ctrl+R`) opens a dialog to rotate the 2D molecule by a specified angle.
- **Add Hydrogens** — **Edit > Add Hydrogens** adds explicit hydrogen atoms based on each atom's current implicit valence (RDKit's `AddHs`).
- **Remove Hydrogens** — **Edit > Remove Hydrogens** removes all hydrogen atoms.
- **Adjust Charge** — **Edit > Adjust Charge** (`Ctrl+E`), below Remove Hydrogens, repairs invalid B/C/N/O formal charges when exactly one of -1, 0, or +1 passes RDKit's valence check (for example, four-bonded nitrogen becomes +1). Valid existing charges, radicals, unsupported elements, and ambiguous cases are preserved. Bonds and hydrogens are unchanged. Supports Undo/Redo; this does not predict protonation states or partial charges.
- **Fuse Atoms** (5.3.3+) — select exactly two atoms and choose **Edit > Fuse Atoms** (`Ctrl+F`) to merge them into one. The atom with the larger atomic number survives — a carbon gives way to a heavier heteroatom, a hydrogen to anything heavier — and between atoms of the same element the one drawn first survives. The removed atom's bonds are re-attached to the survivor, so fusing joins two fragments instead of leaving a duplicate atom. If both atoms are bonded to the same neighbour, the removed atom's bond to it is dropped and the survivor's bond keeps its order and stereo. Supports Undo/Redo. Not available while 2D editing is locked (3D viewer mode).
- **Select All / Clear All** — **Edit > Select All** (`Ctrl+A`) selects everything; **Edit > Clear All** (`Ctrl+Shift+C`) deletes everything on the canvas.
- **Show Chiral Labels** — **View > Show Chiral Labels** displays R/S labels for chiral centers in the 3D view. Label colors, font and size are set in **Settings > 3D Labels**.

## 5. 3D functions

MoleditPy provides functions to generate, display, measure, and edit 3D structures from the drawn 2D structure.

### 5.1. 2D to 3D conversion

1. Draw a molecular structure in the 2D edit view.
2. Click **Convert 2D to 3D** at bottom left, or **Edit > Convert 2D to 3D** (`Ctrl+K`).
3. Progress is shown in the status bar. 3D coordinates are generated using RDKit (ETKDGv2 algorithm), then lightly optimized with a force field (MMFF94 or UFF).
4. On success, the generated 3D structure appears in the 3D view.

**Settings:** choose RDKit, Direct, or Fallback from **Settings > 3D Conversion**. Fallback tries RDKit and then Direct; core conversion does not use Open Babel.

**Conversion modes:**

| Mode | Behavior |
| --- | --- |
| **Fallback (default)** | Tries RDKit first, then Direct |
| **RDKit** | RDKit's ETKDGv2 (Experimental-Torsion Knowledge Distance Geometry) conformer generation; retries with bounds-matrix triangle smoothing and explicit stereochemistry constraints if the first embedding fails |
| **Direct** | Bypasses 3D embedding; keeps your exact 2D layout (Z = 0), adds missing hydrogens geometrically, and preserves stereochemistry via offset Z-coordinates (±1.5 Å) on wedge/dash atoms |

See [Tips for 2D to 3D conversion](./Tips-for-2D-to-3D-conversion) for guidance on choosing between these.

**Stereo check:** after each conversion, every stereocenter drawn with a wedge or hash or labelled R/S, and every double bond labelled E or Z is compared with the 3D result. If any comes out inverted or lost, a **Stereochemistry Check** window lists each one with its drawn and 3D configuration. It also lists stereocenters whose wedges are drawn ambiguously, for example a wedge and a hash on opposite bonds, with "ambiguous" as the drawn configuration: such a drawing specifies no configuration, so the 3D one is arbitrary. Redraw them with a single wedge or hash, or with the wedge and hash on adjacent bonds. It stays on top without blocking the main window, and while it is open the 3D view shows chiral and E/Z labels, the wrong ones in red and the correct ones in the usual color; closing it restores the **View > Show Chiral Labels** setting. Flip the listed stereocenters and double bonds manually in the 3D structure. Direct mode, which does not reliably reproduce stereochemistry, is the usual cause. Turn the check off, or also run it after **Optimize 3D** (off by default), in **Settings > 3D Scene**.

### 5.2. 3D structure optimization

- With a 3D structure displayed, click **Optimize 3D** at bottom right, or **Edit > Optimize 3D** (`Ctrl+L`).
- A more detailed optimization runs using the selected force field (MMFF or UFF).
- If the method fails, an interactive fallback prompt may offer a temporary UFF override.
- The optimized structure is redrawn in the 3D view when complete.

**Settings:** choose the force-field library and method (RDKit MMFF94/MMFF94s/UFF, plus separately installed plugin optimizers) from **Settings > 3D Optimization Settings**.

**Quick select:** right-click **Optimize 3D** to run any available method once, without changing your default.

**Optimization methods:**

| Backend | Supports | Notes |
| --- | --- | --- |
| RDKit | MMFF94s (default), MMFF94, UFF | Falls back to UFF automatically if MMFF94s can't be set up (e.g. transition metals) |
| Plugins | Any optimizer a plugin registers | Appears in **Settings > 3D Optimization Settings** and the **Optimize 3D** right-click menu alongside the built-ins |

See [Force Field Selection: MMFF vs. UFF](./Tips-for-force-field-selection-in-3D-optimization) for a comparison and when to use each.

### 5.3. Changing 3D display style

Select the display style from the **3D Style** dropdown on the right of the main toolbar.

- **Ball & Stick** — atoms as scaled-down van der Waals spheres, bonds as sticks (the standard style).
- **CPK (space-filling)** — atoms as full van der Waals spheres, useful for visualizing molecular volume/shape.
- **Wireframe** — bonds only, as thin lines; atoms not displayed.
- **Stick** — thick bond sticks, small atom spheres.
- **Aromatic ring** — aromatic rings display as single bonds by default; **Settings** can switch this to circles (torus) or Kekulé structures (alternating double bonds).

**Settings:** per-style details (atom size, bond radius, multiple-bond offsets, rendering quality) are in **Settings > Settings...**; atom colors are in **Settings > CPK Colors...**.

### 5.4. 3D view operations

| Action | Input |
| --- | --- |
| Rotate | Left-drag |
| Zoom | Mouse wheel, or `Ctrl`+wheel |
| Pan | Middle-drag, or `Shift`+left-drag |
| Reset view | **View > Reset 3D View** (`Ctrl+Shift+R`) |
| Redraw 3D molecule | **View > Redraw 3D Molecule** |

### 5.5. 3D measurement function ("3D Select" mode)

1. Click **3D Select** on the main toolbar to enable selection and measurement.
2. Click atoms in the 3D view to select them; selected atoms show red labels in order (1, 2, 3, 4).
3. Measurements appear in the upper-left corner of the 3D view depending on selection count:

| Atoms selected | Measurement shown |
| --- | --- |
| 2 | Distance (Å) |
| 3 | Distance (1-2) and angle (1-2-3) (°) |
| 4 | Distance (1-2), angle (1-2-3), and dihedral angle (1-2-3-4) (°) |

4. Clicking elsewhere, or clicking **3D Select** again to exit, clears the selection and measurements.

![3D measurement](https://raw.githubusercontent.com/HiroYokoyama/python_molecular_editor/main/manual/img/measurement.png)

### 5.6. 3D editing function ("3D Drag" mode / Alt key)

Turn on **3D Drag** on the main toolbar, or hold `Alt`, to directly edit atomic coordinates: click and drag an atom to move it in 3D space; the position is confirmed on release.

See [Tips for 3D editing](./Tips-for-3D-editing) for advice on making conformational changes stick after optimization.

### 5.7. Other 3D editing functions (menu 3D Edit)

Available from the **3D Edit** menu when a 3D structure is displayed. Many open a dialog where you select atoms or input parameters.

- **Translation...** — translate the whole molecule or a selected group, by relative shift or to an absolute position.
- **Move Selected Atoms...** — translate/rotate only the selected atoms, numerically (dX/dY/dZ in Å, rotation in degrees around the centroid) or interactively (left-drag to translate, right-drag to rotate).
- **Move Group...** — select and manipulate connected molecular fragments: left-click an atom to select its group (highlighted yellow); `Ctrl`+left-click to add/remove groups; left-drag to move, right-drag to rotate around the combined center of mass; or use the dialog for numeric input.
- **Align to > Axis > (X/Y/Z)-axis...** — rotate/move the molecule so the line through two selected atoms aligns with the chosen axis.
- **Align to > Plane > (XY/XZ/YZ)-plane...** — rotate the molecule so the plane through three or more selected atoms becomes parallel to the chosen coordinate plane.
- **Mirror...** — create a mirror image with respect to a specified plane (XY, XZ, YZ).
- **Adjust Bond Length...** — change the distance between two selected atoms, fixing one side or moving both, with an interactive slider.
- **Adjust Angle...** — change the angle formed by three selected atoms (1-2-3), rotating one side or both, with an interactive slider.
- **Adjust Dihedral Angle...** — change the dihedral angle formed by four selected atoms (1-2-3-4), rotating one side or both, with an interactive slider.
- **Planarize...** — project three or more selected atoms onto their best-fit plane.

![3D Edit menu](https://raw.githubusercontent.com/HiroYokoyama/python_molecular_editor/main/manual/img/3d-edit-menu.png)

### 5.8. Constrained optimization

Geometry dialogs close when Undo, Redo, importing a document, or a calculation replaces the molecule. Reopen the tool to edit the current molecule.

An advanced feature that optimizes the structure (force-field calculation) while holding specific distances, angles, or dihedral angles fixed.

Closing the dialog while optimization is running discards its result without changing the molecule's coordinates. A result is also discarded if the molecule or its geometry changes before completion. Accepted results can be undone. Closing the dialog normally keeps changes made to the constraint list. Closing a running optimization stays responsive; application shutdown completes after the worker exits.

- **Adding constraints** — select **3D Edit > Constrained Optimization...**, click 2/3/4 atoms in the 3D view (for distance/angle/dihedral), then press **Add Constraint** to record the current value in the table.
- **Editing and deleting** — double-click (or select + `Enter`) the **Value** column to edit directly; select row(s) and press **Remove Selected** or `Delete`/`Backspace` to remove; selecting a row highlights its atoms in cyan.
- **Running** — pick the force field (MMFF94s, MMFF94, or UFF; default from **Settings**), then press **Optimize** (or `Enter`) to optimize while preserving all listed constraints.

![Constrained optimization](https://raw.githubusercontent.com/HiroYokoyama/python_molecular_editor/main/manual/img/constrained-opt.png)

### 5.9. Displaying atom information

From **View > 3D Atom Info Display**, choose what to show above each atom in the 3D view: **Show Index** (internal RDKit index), **Show Original ID** (2D-editor ID), **Show XYZ Index** (index in the imported XYZ file), **Show Coordinates (X,Y,Z)**, **Show Element Symbol**, and an **Index Base** submenu (0-based / 1-based). Selecting the same item again turns it off.

## 6. File operations

Perform file operations from the **File** menu. See [File Formats and Import/Export](./File-Formats-and-Import-Export) for the complete list of supported formats and their import/export details.

### 6.1. Project files (.pmeprj)

- **New** (`Ctrl+N`) — clears all current work and starts a new session (confirms first if there are unsaved changes).
- **Open Project...** (`Ctrl+O`) — opens a previously saved project file (`.pmeprj` or `.pmeraw`). A `.pmeraw` file is a Python pickle; MoleditPy reads it with a restricted loader that rejects any code embedded in the file, but because it is a legacy format opening one always asks for confirmation first (`Cancel` is the default button) — from the menu, a drag-and-drop, or the command line alike.
- **Save Project** (`Ctrl+S`) — overwrites the current project file (opens **Save As** if none is set yet). `.pmeprj` (JSON) is the recommended format. A file opened from `.pmeraw` is read-only: `Ctrl+S` never writes the legacy pickle back and opens **Save As** (which only writes `.pmeprj`) instead.
- **Save Project As...** (`Ctrl+Shift+S`) — saves the current work as a project file under a new name or location.

### 6.2. Import

- **Import > MOL/SDF File...** — loads a MOL/SDF file as a 2D structure (2D coordinates are recalculated; stereochemistry is preserved). Appended to the canvas, not overwritten. If an SDF file holds more than one molecule, a **Select Molecule** window lists them (number, name and formula) so you can choose which one to load; records that cannot be read are greyed out.
- **Import > SMILES...** / **Import > InChI...** — dialog to input a string, added to the canvas as a 2D structure, to the right of anything already drawn. Stereocenters the string specifies are drawn with wedges and given their R/S labels, so their configuration is fixed. Pseudo-asymmetric (r/s) centers keep their wedges but get no label.
- **Import > 3D MOL/SDF (3D View Only)...** — loads a MOL/SDF file with 3D coordinates into the 3D view only (clears the 2D editor); enters 3D viewer mode. A multi-molecule SDF asks which molecule to open, as above.
- **Import > 3D XYZ (3D View Only)...** — loads an XYZ file into the 3D view only, with bonds estimated from interatomic distances; enters 3D viewer mode.

### 6.3. Export

- **Export > PME Raw Format...** — legacy binary format (`.pmeraw`, Python pickle — only open files you created yourself).
- **Export > 2D Formats > MOL File...** — current 2D structure as a MOL file.
- **Export > 2D Formats > PNG/SVG Image...** — current 2D edit view, with an optional transparent background.
- **Export > 3D Formats > MOL File...** / **XYZ File...** — currently displayed 3D structure.
- **Export > 3D Formats > PNG Image...** — current 3D view, with an optional transparent background.
- **Export > 3D Formats > STL File...** — current 3D model with no color, for 3D printing.
- **Export > 3D Formats > OBJ/MTL (with colors)...** — current 3D model as a companion OBJ/MTL pair with color information.

## 7. Molecular analysis

**Analysis > Show Analysis...** opens a dialog that calculates and displays properties of the molecule currently shown in the 3D view (not available for structures loaded from XYZ files), including:

- SMILES string
- InChI string / InChIKey
- Molecular formula
- Molecular weight
- Exact mass
- Heavy atom count
- Number of rings
- LogP (octanol-water partition coefficient)
- TPSA (topological polar surface area)
- Number of hydrogen bond donors/acceptors

Each value has a **Copy** button next to it.

![Molecular analysis](https://raw.githubusercontent.com/HiroYokoyama/python_molecular_editor/main/manual/img/analysis.png)

## 8. Settings

Configure 2D and 3D display settings via **Settings > Settings...**. Click **Apply** to reflect changes immediately, or **OK** to apply and close. **Reset Current Tab** / **Reset All** revert to defaults (also available from **Settings > Reset All Settings**). Settings persist across launches.

**2D Settings tab:**

| Setting | Default |
| --- | --- |
| 2D canvas background color | `#FFFFFF` |
| Bond color | `#222222` |
| Bond width | `3.0` |
| Double bond spacing | `5.0` |
| Triple bond spacing | `6.0` |
| Bond cap style (Round/Flat/Square) | `Round` |
| Wedge bond width | `8.0` |
| Dash count | `8` |
| Atom label font size | `22` |
| Atom font family | `Arial` |
| Atom font bold / italic / underline | Bold on, italic/underline off |
| Use bond color for atom labels | Off |
| Template snapping distance (px) | `14.0` |
| Atom hit / snap distance (px) (was "Bond snapping distance") | `14.0` |
| Enable atom fusing for templates | On |
| Template fusing distance (px) | `5.0` |

**2D Cleanup tab:**

Controls how **Clean Up 2D** (`Ctrl+J`) regenerates the layout.

| Setting | Default |
| --- | --- |
| Prefer CoordGen for cleanup | Off |
| Canonical orientation | On |
| Use ring templates | Off |
| Straighten bonds | Off |
| Avoid clashes | Off |

- **Prefer CoordGen** switches to RDKit's CoordGen algorithm, which usually lays out rings more cleanly. CoordGen ignores *canonical orientation*, *ring templates* and *avoid clashes*, so those three are greyed out while it is on.
- **Canonical orientation** rotates the result into RDKit's canonical orientation. Cleanup always regenerates coordinates from scratch, so turning this off yields the generator's raw orientation — it does *not* preserve the orientation from before cleanup.
- **Use ring templates** applies RDKit's built-in shapes for strained polycyclic systems; only a small set of ring systems has a template, so most structures are unchanged.
- **Straighten bonds** rotates the result so most bonds sit at 30°/90°. This applies with either generator.
- **Avoid clashes** samples extra layouts to reduce overlap, mostly helping flexible acyclic chains, and is slower on large molecules.

**Scene (3D) tab:**

| Setting | Default |
| --- | --- |
| Background color | `#919191` |
| Show/hide 3D axes | Shown |
| Lighting enabled | On |
| Light intensity | `1.0` |
| Specular (shininess) / specular power | `0.20` / `20` |
| Camera projection mode | Perspective |
| Mouse rotation sensitivity | `1.0` (window-size independent multiplier) |
| Real-time 3D drag | On — updates the structure continuously while dragging; turn off to only apply the move on release. Structures larger than 300 atoms always use release-only updates |
| Rotate Groups: Follow Mouse | Off — when on, right-drag rotation must start on an atom of the group and that atom follows the cursor |
| Stereo check (R/S, E/Z) after 3D conversion | On |
| Stereo check (R/S, E/Z) after 3D optimization | Off |

**3D Labels tab:**

| Setting | Default |
| --- | --- |
| Label colors — Atom Info: Index / Original ID / XYZ Index / Element Symbol / Coordinates | `#003366` / `#009000` / `#8B0000` / `#000000` / `#000000` |
| Label colors — Stereo: Chiral (R/S) / E/Z | `#0000FF` / `#006400` |
| Label colors — Tool: Selection / Measurement / Constraint | `#FFFF00` / `#FF0000` / `#00FFFF` |
| Background color / opacity (shared; opacity 0 = transparent) | `#808080` / `0.50` |
| Font family (Arial, Courier or Times) | Arial |
| Font size (shared) | 18 pt |
| Font style | Bold |

**Display style tabs (Ball & Stick, CPK, Wireframe, Stick):**

| Style | Atom scale | Bond radius | Resolution | Notes |
| --- | --- | --- | --- | --- |
| Ball & Stick | `1.0` | `0.1` | `16` | Double/triple bond offset factor `2.0`; radius factor `0.8`/`0.75` |
| CPK | `1.0` | — | `32` | Space-filling van der Waals spheres |
| Wireframe | — | `0.02` | `6` | Double/triple bond offset factor `3.0`; radius factor `0.8`/`0.75` |
| Stick | — | `0.15` | `16` | Double/triple bond offset factor `1.5`/`1.0`; radius factor `0.6`/`0.4` |

**Other tab:**

| Setting | Default |
| --- | --- |
| Skip chemical validity checks on XYZ import | Off |
| Display aromatic rings as Kekulé structures | Off |
| Display aromatic rings as circles (torus) in 3D | Off |
| Aromatic torus thickness factor | `0.6` |

You can also change atom colors via **Settings > CPK Colors...**, and the default 2D-to-3D conversion / 3D optimization method via **Settings > 3D Conversion** and **Settings > 3D Optimization Settings** (see [5.1](#51-2d-to-3d-conversion) and [5.2](#52-3d-structure-optimization)).

![3D settings](https://raw.githubusercontent.com/HiroYokoyama/python_molecular_editor/main/manual/img/3d-setting.png)

## 9. Plugin system

MoleditPy supports extending its functionality through Python scripts.

### 9.1. Plugin management

Open the Plugin Manager via **Plugin > Plugin Manager...** to view, reload, and remove installed plugins, and see each one's load status. Installs, removals and enable/disable changes made there take effect when the dialog closes (5.3.3+); **Reload Plugins** applies them immediately. See [Using Plugins](./Using-Plugins) for the full picture, including safe mode.

### 9.2. Installing plugins

- **Drag & drop** — open the Plugin Manager and drop a `.py`/`.zip` file (or folder) onto the window; it shows the SHA-256 hash for you to compare with the reviewed file's hash before confirming.
- **Command line** — `moleditpy --install-plugin PATH` installs headlessly, with a terminal confirmation prompt.
- **Manual install** — place custom scripts directly in `~/.moleditpy/plugins`.

### 9.3. Finding plugins

Browse and download official plugins from the [Plugin Explorer](https://hiroyokoyama.github.io/moleditpy-plugins/explorer/), or install and use the **Plugin Installer** plugin to browse and install updates directly from inside MoleditPy — it compares every download's SHA-256 hash with the official registry to confirm that the file is unchanged from the reviewed version. A mismatch blocks installation. See the [moleditpy-plugins wiki](https://github.com/HiroYokoyama/moleditpy-plugins/wiki) for the full catalogue.

## 10. Keyboard shortcuts

See [Keyboard Shortcuts](./Keyboard-Shortcuts) for the complete reference. The most-used shortcuts:

| Key | Action |
| --- | --- |
| `Space` | Select mode / Select All |
| `1` / `2` / `3` | Single / double / triple bond |
| `W` / `D` | Wedge / dash bond |
| `Ctrl+E` | Adjust Charge |
| `Ctrl+F` | Fuse Atoms |
| `Ctrl+Z` / `Ctrl+Y` | Undo / Redo |
| `Ctrl+J` | Clean Up 2D |
| `Ctrl+K` | Convert 2D to 3D |
| `Ctrl+L` | Optimize 3D |
| `Alt` (hold, in 3D view) | Temporary 3D Drag mode |

## 11. Version / license

- **Author:** Hiromichi Yokoyama
- **License:** LGPL-3.0-or-later
- **Repository:** <https://github.com/HiroYokoyama/python_molecular_editor>
- **DOI:** 10.5281/zenodo.17268532

Check the version from **Help > About**, or via `moleditpy --version` on the command line.

## See also

- [File Formats and Import/Export](./File-Formats-and-Import-Export) — full format reference
- [Keyboard Shortcuts](./Keyboard-Shortcuts) — every shortcut, including 2D-editor context-sensitive keys
- [Using Plugins](./Using-Plugins) — installing, managing, and using plugins
- [Command-Line Options](./Command-Line-Options) — every CLI flag and environment variable
- [Troubleshooting Common Issues](./Troubleshooting-Common-Issues)

## Illustrated workflow reference

### Example 1: benzene drawing, conversion, measurement, and export

These five images follow the same benzene molecule and correspond to the [illustrated tutorial](./Your-First-Molecule). The distance is 1.087 Å for H–C; the four-atom selection is H–C–C–H.

![2D drawing / 2D 描画](images/tutorial-benzene-2d.png)

![3D conversion / 3D 変換](images/tutorial-benzene-3d.png)

![H–C distance / H–C 距離](images/tutorial-benzene-distance.png)

![H–C–C–H angle and dihedral / 角度と二面角](images/tutorial-benzene-dihedral.png)

![Bottom-right Export 3D / 右下の Export 3D](images/tutorial-benzene-export.png)

### Example 2: constrained ethane

This is a separate example. Prepare ethane using [example 2 in the 3D editing guide](./Tips-for-3D-editing). The image demonstrates a 0° dihedral target, rather than continuing the benzene measurements.

![Ethane dihedral constraint / エタンの二面角拘束](images/constrained-optimization.png)

### Example 3: a chiral molecule

This separate example has a stereocenter bonded to Br, Cl, F, and I. Follow the [stereochemistry guide](./Stereochemistry).

![S configuration / S 配置](images/stereochemistry.png)

### Display and checking settings

These settings apply across molecules.

![3D Scene settings / 3D Scene 設定](images/settings-3d-scene.png)

[Security and plugin trust](./Security-and-Trust)
