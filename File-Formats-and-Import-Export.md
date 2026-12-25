# File Formats and Import/Export

[Home](./Home) · [Quick start](./Quick-Start) · [Illustrated tutorial](./Your-First-Molecule) · [日本語](./File-Formats-and-Import-Export-JP)


## On this page

- [Choose by task](#choose-by-task)
- [1. Native project format](#1-native-project-format)
- [2. 2D structural formats](#2-2d-structural-formats)
- [3. 3D structural formats](#3-3d-structural-formats)
- [4. Image / rendering export](#4-image--rendering-export)
- [5. What plugins add on top](#5-what-plugins-add-on-top)
- [6. See also](#6-see-also)

## Choose by task

| Task | Format/action |
| --- | --- |
| Resume editing later | **Save Project** as `.pmeprj` |
| Send a 2D structure to another editor | **Export > 2D Formats > MOL** |
| Send the current 3D coordinates | **Export > 3D Formats > XYZ / MOL** |
| Use a 2D drawing in a paper or presentation | PNG / SVG |
| Capture the current 3D display | **3D Formats > PNG** |
| Share a colored 3D model | Keep the OBJ and MTL files together |

![The 3D export menu](images/tutorial-benzene-export.png)

*For benzene, the bottom-right Export 3D menu offers MOL, XYZ, and PNG. File > Export > 3D Formats is also available; use 2D Formats for the drawing.*

[For a separate chiral-molecule example, see the stereochemistry guide.](./Stereochemistry)

This page lists the file formats MoleditPy can open, import, save and export. "2D" formats fill the 2D editor; "3D" formats use the 3D viewer only.

-----

## 1. Native project format

### `.pmeprj` — PME Project (JSON)

The recommended, default format (`File ▸ Save Project` / `Ctrl+S`, `Save Project As...` / `Ctrl+Shift+S`). It is UTF-8 JSON and stores the editing session: the 2D drawing (atoms, bonds, charges, radicals, stereo), the 3D structure, chiral labels, and any state that plugins save into the project.

A file without the PME Project marker is rejected (*"This file is not a valid PME Project format."*). A different format version gives a warning but the file is still loaded. A corrupt or missing file shows an error dialog with the reason.

Open a project with `File ▸ Open Project...` (`Ctrl+O`), by dragging the file onto the window, or from the command line.

### `.pmeraw` — PME Raw (legacy, Python pickle)

- **Security:** this format is Python `pickle`. MoleditPy loads it with a restricted loader that rejects code embedded in the file and reports such a file as "Invalid project file format". Still, open only `.pmeraw` files you made yourself, and share `.pmeprj` instead.
- Opening one (menu, drag-and-drop or command line) first asks *"Open Raw Project File?"*; the default is `Cancel`.
- A document opened from `.pmeraw` is read-only: `Ctrl+S` opens `Save As`, which writes `.pmeprj`. Only `Export ▸ PME Raw Format...` writes `.pmeraw`.

-----

## 2. 2D structural formats

### MOL / SDF — import

`File ▸ Import ▸ MOL/SDF File...`

- An SDF with several molecules opens a **Select Molecule** window listing each record's number, name and formula. Unreadable records are greyed out. Cancel leaves the canvas unchanged.
- Stereochemistry (wedge/dash, E/Z) is preserved, even when 2D coordinates have to be recalculated.
- The structure is added to the right of what is already on the canvas; it does not replace it.
- A file that cannot be read shows a "MOL Import Error" dialog.

### MOL — export (2D)

`File ▸ Export ▸ 2D Formats ▸ MOL File...` writes the current 2D structure.

### SMILES / InChI — import only

`File ▸ Import ▸ SMILES...` / `InChI...` adds the molecule to the right of the existing drawing (or in the centre of an empty canvas). Stereocenters given in the string get R/S labels, so their configuration stays fixed; unspecified and pseudo-asymmetric (r/s) centers are not labelled. An invalid string shows "Invalid SMILES"/"Invalid InChI" on the status bar.

There is no SMILES/InChI export action. **Analysis ▸ Show Analysis...** shows the SMILES and InChI of the current molecule, with copy buttons.

-----

## 3. 3D structural formats

### XYZ — import (3D-viewer-only)

`File ▸ Import ▸ 3D XYZ (3D View Only)...`

- The import clears the 2D editor and shows the molecule in the 3D view only.
- Files with or without the two header lines are accepted. If fewer atoms are present than declared, those present are loaded with a warning.
- Unknown symbols and dummy tokens are loaded as ghost atoms (`*`). XYZ export writes standard symbols, so keep the source file if your custom labels matter (see [Dummy and ghost atoms](./Tips-for-working-with-Dummy-Atoms)).
- Bonds are determined automatically at charge 0. If that fails, or "Always ask molecular charge on import XYZ file" is on, the **Import XYZ Charge** dialog asks for the total charge. **Skip chemistry** estimates bonds from interatomic distances instead.
- Chemistry is skipped entirely when the file has ghost atoms or "Skip chemistry checks on import XYZ file" is on.
- For files with a transition metal, lanthanide or actinide, a message says bonds will be estimated from distances; OK loads the file, Cancel loads nothing.

### XYZ — export (3D)

`File ▸ Export ▸ 3D Formats ▸ XYZ File...` writes the comment line as `chrg = {charge}  mult = {multiplicity} | Generated by MoleditPy Ver. {VERSION}`, with coordinates to 8 decimal places.

### 3D MOL/SDF — import (3D-viewer-only)

`File ▸ Import ▸ 3D MOL/SDF (3D View Only)...` keeps the bond orders and stereo data of the file and generates 3D coordinates if it has none. It clears the 2D editor. For several molecules, you choose one as above.

### MOL — export (3D)

`File ▸ Export ▸ 3D Formats ▸ MOL File...` writes the 3D structure shown, including stereo.

-----

## 4. Image / rendering export

| Menu item (`File ▸ Export`) | Output |
| --- | --- |
| `2D Formats ▸ PNG Image...` / `SVG Image...` | The drawing (atoms and bonds), cropped with a margin; you can choose a transparent background |
| `3D Formats ▸ PNG Image...` | The 3D view as displayed; transparent background optional |
| `3D Formats ▸ STL File...` | Binary STL without colour, for 3D printing |
| `3D Formats ▸ OBJ/MTL (with colors)...` | A `.obj` and `.mtl` pair with the colours, including per-atom colours; keep the two files together |

-----

## 5. What plugins add on top

The formats above are everything the **main app** itself reads/writes. Several official plugins extend this considerably — see the [moleditpy-plugins wiki](https://github.com/HiroYokoyama/moleditpy-plugins/wiki) for the full catalogue, but notably:

- **OpenBabel Conversion Tool** — imports many additional chemical formats via OpenBabel, with multi-molecule (multi-frame) support.
- **Paste from ChemDraw** — pastes structures directly from the ChemDraw clipboard format.
- **Animated XYZ Giffer** — opens multi-frame/trajectory XYZ files and exports GIF animations.
- **Blender Export** / **Blender Export Pro** / **POV-Ray Export** — export the 3D scene as a Blender Python script or POV-Ray scene file for external rendering.
- **CIF Viewer** — opens `.cif` crystal structure files (visualization only; see the [moleditpy-plugins wiki](https://github.com/HiroYokoyama/moleditpy-plugins/wiki) for details).
- **Cube File Viewer** / **Cube File Viewer Advanced** / **Mapped Cube Viewer** / **Orbital Comparator** — open Gaussian `.cube` volumetric-data files.
- **Gaussian Result Analyzer** — opens Gaussian `.log`/`.out` output and `.fchk` checkpoint files.
- **ORCA Result Analyzer** — open ORCA `.out` output files.
- **Encrypted Project** — adds a password-protected `.pmeenc` save/load format (AES-128).
- **DECIMER Image Importer** — imports structures from PNG/JPG images via deep-learning OCSR.

-----

## 6. See also

- [User Manual](./User-Manual) — walkthrough of the File menu in context
- [Command-Line Options](./Command-Line-Options) — opening a file directly from the command line
- [moleditpy-plugins wiki](https://github.com/HiroYokoyama/moleditpy-plugins/wiki) — every plugin that adds an additional format
