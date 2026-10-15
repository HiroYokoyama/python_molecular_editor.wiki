# Your first molecule: draw, convert, measure, and export

[Home](./Home) · [Quick start](./Quick-Start) · [Illustrated tutorial](./Your-First-Molecule) · [日本語](./Your-First-Molecule-JP)

This walkthrough uses only built-in tools. Install with the [Quick start](./Quick-Start), then launch `moleditpy --safe` to follow without loading plugins. Screenshots show the Windows UI; menu names also apply on macOS and Linux.


## On this page

- [1. Place a benzene ring](#1-place-a-benzene-ring)
- [2. Generate the 3D structure](#2-generate-the-3d-structure)
- [3. Measure a bond](#3-measure-a-bond)
- [4. Save your work and export coordinates](#4-save-your-work-and-export-coordinates)
- [5. Try constraints and stereochemistry next](#5-try-constraints-and-stereochemistry-next)

## 1. Place a benzene ring

1. Move the pointer into the empty **left-hand 2D canvas**.
2. Press `4`, or select the benzene icon in the **Templates** toolbar.
3. Click once in the canvas. You should see a six-membered ring with alternating double bonds.
4. Check the formula in the lower-right status bar: benzene is **C6H6**. Carbon labels and attached hydrogens are normally implicit in the 2D drawing.

![Benzene placed in the left 2D canvas; the right 3D view is still empty](images/tutorial-benzene-2d.png)

*At this stage, only the 2D drawing exists. The empty 3D panel is expected.*

Use `Ctrl+Z` to undo an accidental placement. Right-click deletes an atom or bond under the pointer, so use it deliberately. `Ctrl+J` (**Clean Up 2D**) rearranges the drawing; it does not generate 3D coordinates.

## 2. Generate the 3D structure

Click **Convert 2D to 3D** below the left canvas, or press `Ctrl+K`. Wait for the status bar to report completion. The right panel should now show benzene and its hydrogens.

![Benzene shown as a 2D drawing and a generated ball-and-stick 3D model](images/tutorial-benzene-3d.png)

*The completed conversion in this example used RDKit and MMFF94s. Your camera angle may differ.*

Rotate by left-dragging in the 3D panel; zoom with the wheel. **View > Reset 3D View** (`Ctrl+Shift+R`) restores the camera. **Optimize 3D** (`Ctrl+L`) relaxes an existing 3D structure; converting again regenerates it from the 2D drawing and can replace manual 3D edits.

If conversion fails, inspect bond orders, charges, and valence first. Read [2D-to-3D conversion](./Tips-for-2D-to-3D-conversion) before trying Direct mode: Direct is a starting geometry, not a stereochemically validated result.

## 3. Measure a bond

1. Click **3D Select** on the top toolbar.
2. Click a hydrogen atom, then the carbon bonded to it, in the 3D model.
3. Red labels **1** and **2** identify the picked atoms. The upper-left corner of the 3D panel reports the distance in ångströms (Å).

![Hydrogen selected as atom 1 and carbon as atom 2, showing an H–C distance of 1.087 angstrom](images/tutorial-benzene-distance.png)

*This geometry gives 1.087 Å for the selected H–C bond. This is an example measurement; the operation does not constrain the bond to that value.*

Select a third atom for an angle and a fourth for a dihedral. **The selection order matters**: the angle is 1–2–3 and the dihedral is 1–2–3–4.

![Four atoms selected in benzene with distance, angle, and dihedral readouts](images/tutorial-benzene-dihedral.png)

*This adds the neighboring carbon and hydrogen to the same H–C selection. The readouts show 1.087 Å, 120.00°, and a dihedral close to 0°.*

Click empty space to clear picks. Turn **3D Select** off before rotating with ordinary left-drag gestures. More controls are in [Keyboard Shortcuts](./Keyboard-Shortcuts).

## 4. Save your work and export coordinates

Save an editable session with **File > Save Project** (`Ctrl+S`) as `benzene.pmeprj`. A project keeps editing state; an exported XYZ is a coordinate file for another program.

Use **Export 3D at the bottom right** of the 3D panel and choose **Export as XYZ...** or **Export as MOL...**. **Export as PNG...** saves an image of the current 3D display.

The menu-bar route **File > Export > 3D Formats** is also available. Use **File > Export > 2D Formats** to export the 2D drawing.

![Benzene with the bottom-right Export 3D menu showing MOL, XYZ, and PNG options](images/tutorial-benzene-export.png)

*The bottom-right Export 3D menu is open, with the same benzene molecule used throughout this walkthrough.*

Keep `.obj` and its companion `.mtl` together when sharing a colored 3D model. XYZ stores symbols and coordinates but does not explicitly store bond orders. See [File Formats and Import/Export](./File-Formats-and-Import-Export) for format trade-offs.

## 5. Try constraints and stereochemistry next

- [3D editing](./Tips-for-3D-editing): measure a torsion, change its target in **Constrained Optimization**, and optimize with that restraint.
- [Stereochemistry](./Stereochemistry): set R/S and E/Z, convert, and inspect the 3D configuration.
- [User Manual](./User-Manual): full controls, molecular analysis, and settings.
- [Using Plugins](./Using-Plugins): restart normally before adding optional tools; safe mode skips them.
