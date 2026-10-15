# Working with dummy and ghost atoms

[Home](./Home) · [Quick start](./Quick-Start) · [Illustrated tutorial](./Your-First-Molecule) · [日本語](./Tips-for-working-with-Dummy-Atoms-JP)

MoleditPy can **open XYZ coordinates containing dummy/ghost atoms in its built-in 3D viewer**. A plugin is not required for this. Coordinate viewing and force-field optimization have different requirements: a dummy is not an ordinary chemical element with MMFF/UFF parameters.

## Open an XYZ containing a ghost atom

1. Save your current work as a `.pmeprj` project first. Viewer-only import clears the 2D canvas.
2. Choose **File > Import > 3D XYZ (3D View Only)...** and select the file.
3. Inspect the atom positions and estimated bonds in the 3D view. The file is shown as coordinates rather than a new editable 2D molecular drawing.

For example, this headed XYZ has two real atoms and one ghost point:

```text
3
H2 with a ghost point
H  0.000  0.000  0.000
H  0.740  0.000  0.000
XX 0.370  0.000  1.000
```

The importer maps dummy tokens and unknown element labels to RDKit's wildcard `*`. It also accepts separator columns such as `XX : 0.370 0.000 1.000`. When a dummy is present, chemical bond-order determination and sanitization are skipped; bonds are estimated from distances, with a bond-free fallback if estimation fails. A displayed bond is therefore not evidence of a chemically meaningful bond to the ghost point.

## Optimization and editing

- Do not expect MMFF/UFF optimization of an entire structure containing dummy atoms to work. Their physical parameters are not defined like those of real atoms.
- If a ghost point is only a probe or marker, optimize the real molecule first, then add the point to its coordinate file.
- For a table-based coordinate editing workflow, the optional **XYZ Editor** plugin can help. Install it via [Using Plugins](./Using-Plugins), then restart normally: safe mode skips plugin loading.
- Keep the original XYZ if its custom labels matter. Import normalizes them to wildcard atoms internally; exported symbols and downstream interpretation should be checked rather than assumed to preserve every input label.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| 2D drawing disappears | XYZ import intentionally enters 3D-viewer-only mode; reopen the saved project to resume 2D work |
| Wrong or missing bonds | XYZ has no explicit bond orders; use a MOL/SDF with real bond information when appropriate |
| Optimization fails | Remove dummy points from the optimization input, optimize the real structure, then restore the points |
| Nonstandard labels change | Preserve the source file and inspect the exported coordinate symbols |

See [File Formats](./File-Formats-and-Import-Export), [3D editing](./Tips-for-3D-editing), and [force-field selection](./Tips-for-force-field-selection-in-3D-optimization).
