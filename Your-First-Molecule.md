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

![Benzene placed in the left 2D canvas; the right 3D view is still empty](images/first-molecule-2d.png)

*At this stage, only the 2D drawing exists. The empty 3D panel is expected.*

Use `Ctrl+Z` to undo an accidental placement. Right-click deletes an atom or bond under the pointer, so use it deliberately. `Ctrl+J` (**Clean Up 2D**) rearranges the drawing; it does not generate 3D coordinates.

## 2. Generate the 3D structure

Click **Convert 2D to 3D** below the left canvas, or press `Ctrl+K`. Wait for the status bar to report completion. The right panel should now show benzene and its hydrogens.

![Benzene shown as a 2D drawing and a generated ball-and-stick 3D model](images/first-molecule-3d.png)

*The completed conversion in this example used RDKit and MMFF94s. Your camera angle may differ.*

Rotate by left-dragging in the 3D panel; zoom with the wheel. **View > Reset 3D View** (`Ctrl+Shift+R`) restores the camera. **Optimize 3D** (`Ctrl+L`) relaxes an existing 3D structure; converting again regenerates it from the 2D drawing and can replace manual 3D edits.

If conversion fails, inspect bond orders, charges, and valence first. Read [2D-to-3D conversion](./Tips-for-2D-to-3D-conversion) before trying Direct mode: Direct is a starting geometry, not a stereochemically validated result.

## 3. Measure a bond

1. Click **3D Select** on the top toolbar.
2. Click two neighboring carbon atoms in the 3D model, in order.
3. Red labels **1** and **2** identify the picked atoms. The upper-left corner of the 3D panel reports the distance in ångströms (Å).

![Two carbon atoms selected with a distance of 1.395 angstrom shown](images/measure-distance.png)

*This geometry gives 1.395 Å for the selected C–C bond. This is an example result, not a value the program forces every bond to take.*

Select a third atom for an angle and a fourth for a dihedral. **The selection order matters**: the angle is 1–2–3 and the dihedral is 1–2–3–4.

![Four atoms selected in benzene with distance, angle, and dihedral readouts](images/measure-dihedral.png)

*In this four-atom example, the first pair is H–C, so its 1.087 Å distance differs from the C–C example above. The nearly zero dihedral illustrates the selected atoms' planarity.*

Click empty space to clear picks. Turn **3D Select** off before rotating with ordinary left-drag gestures. More controls are in [Keyboard Shortcuts](./Keyboard-Shortcuts).

## 4. Save your work and export coordinates

Save an editable session with **File > Save Project** (`Ctrl+S`) as `benzene.pmeprj`. A project keeps editing state; an exported XYZ is a coordinate file for another program.

For coordinates, use **File > Export > 3D Formats > XYZ File...** or **MOL File...**. Choose **2D Formats** for the drawing rather than the 3D model.

![File Export menu expanded to show 3D MOL, XYZ, PNG, STL, and OBJ/MTL options](images/export-3d.png)

*This menu screenshot uses a different, chiral molecule. The export choices are the same for benzene.*

Keep `.obj` and its companion `.mtl` together when sharing a colored 3D model. XYZ stores symbols and coordinates but does not explicitly store bond orders. See [File Formats and Import/Export](./File-Formats-and-Import-Export) for format trade-offs.

## 5. Try constraints and stereochemistry next

- [3D editing](./Tips-for-3D-editing): measure a torsion, change its target in **Constrained Optimization**, and optimize with that restraint.
- [Stereochemistry](./Stereochemistry): set R/S and E/Z, convert, and inspect the 3D configuration.
- [User Manual](./User-Manual): full controls, molecular analysis, and settings.
- [Using Plugins](./Using-Plugins): restart normally before adding optional tools; safe mode skips them.
