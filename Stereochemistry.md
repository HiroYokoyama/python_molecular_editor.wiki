# Stereochemistry: specify and check R/S and E/Z

[Home](./Home) · [Quick start](./Quick-Start) · [Illustrated tutorial](./Your-First-Molecule) · [日本語](./Stereochemistry-JP)

Use the 2D drawing to specify a configuration, then inspect the generated 3D structure. A pleasant-looking 3D model alone does not confirm stereochemistry.


## On this page

- [Set a tetrahedral center](#set-a-tetrahedral-center)
- [Specify a double bond](#specify-a-double-bond)
- [Check after conversion](#check-after-conversion)
- [Resolve a mismatch](#resolve-a-mismatch)

## Set a tetrahedral center

1. Draw the atom and its substituents with the correct elements, bonds, and charges.
2. Choose **Toggle R/S** (R⇌S, between Dash and E/Z on the toolbar), then click the stereocenter to cycle **R → S → unspecified**. Alternatively hover the atom and press `R`.
3. Right-click in that tool to remove the assigned R/S label. Only stereocenters can be labelled.
4. Inspect the `(R)` or `(S)` next to the atom. This is an explicit configuration label, rather than the element symbol.

The label takes priority over conflicting wedge/hash bonds; the drawing updates conflicting stereo bonds to match. It is retained in projects, undo/redo, and copied fragments. Exporting a 2D MOL writes stereochemistry as wedge bonds for other software to read.

![A tetrahedral carbon with Br, Cl, F, and I, labelled S in both 2D and 3D](images/stereochemistry.png)

*The 2D `(S)` and the 3D `S` refer to the same center. Rotating the camera changes the view, not the configuration.*

## Specify a double bond

Use the **E/Z** tool on a stereogenic double bond and check the label. Then convert to 3D. See the [User Manual](./User-Manual) for drawing tools and the [shortcut reference](./Keyboard-Shortcuts) for context-sensitive keys.

## Check after conversion

**Settings > Settings... > 3D Scene** controls the stereochemistry check. **Check After 3D Conversion** is on by default; checking after optimization is optional.

![3D Scene settings showing separate checks after conversion and optimization](images/settings-3d-scene.png)

*The lower part of the tab controls checking; the 3D Labels tab controls label appearance.*

When a specified center or double bond is inverted or loses its configuration, **Stereochemistry Check** lists it. Ambiguous wedge drawings are also reported. Wedges and hashes are read the way RDKit reads them, including a stereo bond whose narrow end is on the neighbour rather than the stereocenter; before 5.3.3 such drawings (common in RDKit depictions, e.g. tetrodotoxin) could convert to the inverted isomer. A stereocenter's own wedge or hash takes precedence over wedges pointing into it from neighbouring centers, and an atom that only ends a wedge is not given a configuration RDKit does not read there. When a center's two plain bonds form a straight line (a T-shape), a line drawn exactly straight, as angle snapping draws it, reads like the usual 120-degree layout; a line that bends even slightly reads by the side it bends to, as RDKit reads it. Since 5.3.4 this no longer depends on the installed RDKit version, and a wedge whose neighbours are drawn almost on top of each other no longer loses its center. While the window is open, stereo labels are displayed in 3D, with mismatches highlighted in red. Closing it restores the prior label-display setting.

## Resolve a mismatch

1. Confirm the intended configuration in the 2D drawing. Prefer a clear R/S label or an unambiguous wedge/hash arrangement.
2. Check the conversion method. **Direct** transfers drawing coordinates and is especially likely to need manual stereo correction.
3. Correct the 3D structure using the 3D editing tools, then inspect it again before export. The warning does not automatically repair the structure.
4. Save the project and export a format suitable for the receiving program. XYZ has no explicit bond-order or stereo fields; a receiving program must infer these from geometry.

See [2D-to-3D conversion](./Tips-for-2D-to-3D-conversion), [3D editing](./Tips-for-3D-editing), and [File Formats](./File-Formats-and-Import-Export).
