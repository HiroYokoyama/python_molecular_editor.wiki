# Force field selection: MMFF (94/94s) vs. UFF

[Home](./Home) · [Quick start](./Quick-Start) · [Illustrated tutorial](./Your-First-Molecule) · [日本語](./Tips-for-force-field-selection-in-3D-optimization-JP)

When you run **Optimize 3D**, you choose a force field to calculate the molecule's energy. This page compares MMFF and UFF so you can pick the right one for your molecule.


## On this page

- [Choose by parameter coverage](#choose-by-parameter-coverage)
- [Inspect the result](#inspect-the-result)
- [Where to choose the force field](#where-to-choose-the-force-field)
- [Backends and their force fields](#backends-and-their-force-fields)
- [See also](#see-also)
- [Illustrated controls](#illustrated-controls)

## Choose by parameter coverage

| Method | Use and limits |
| --- | --- |
| MMFF94s / MMFF94 | Relax organic molecules with available parameters; atom type, bonding, and charge matter as well as element |
| UFF | Broader element coverage; it does not guarantee suitable parameters or reliable geometries for every metal complex or coordination environment |

MoleditPy defaults to MMFF94s for the RDKit backend. MMFF94 and MMFF94s are parameter variants; do not interpret MMFF94s as a general failure-proof option or an exact planarity constraint. Inspect the result with either variant.

RDKit exposes `MMFFHasAllMoleculeParams` and `UFFHasAllMoleculeParams` to check parameter coverage. Available parameters do not establish accuracy for a research system. See the [official RDKit reference](https://www.rdkit.org/docs/source/rdkit.Chem.rdForceFieldHelpers.html).

## Inspect the result

- Check atom clashes, bond lengths, angles, and intended R/S or E/Z.
- Record the force field and calculation conditions. Avoid comparing energies computed under different methods as if they shared one scale.
- Distinguish free and constrained optimization. A restrained structure may relax to a different conformation when the restraints are removed.

## Where to choose the force field

The force field/backend selectors live in **Settings > 3D Optimization Settings** (sets the default for the **Optimize 3D** button and `Ctrl+L`), and in **3D Edit > Constrained Optimization...** (per-run "Force Field" dropdown, defaulting to the Settings value). Right-click **Optimize 3D** for a one-off run with a different method without changing your default. See [3D structure optimization](./User-Manual#52-3d-structure-optimization) in the User Manual.

## Backends and their force fields

| Backend | Available Force Fields |
| :--- | :--- |
| **RDKit** (always available) | MMFF94s (default), MMFF94, UFF |
| **Open Babel** (optional dependency) | MMFF94s, MMFF94, UFF, **GAFF** (General Amber Force Field), **Ghemical** |
| **Plugins** | Some installed plugins register their own optimizers, which then appear alongside the built-in force fields in both menus above. |

> MoleditPy 5 uses the same `moleditpy` package on Windows, macOS, and Linux, including official Open Babel wheels. It requires Python 3.10–3.14. Upgrade an existing Linux environment by removing `moleditpy-linux` and `openbabel-wheel` before installing `moleditpy`. Plugins and scripts that use both native libraries must load RDKit before Open Babel; the reverse order can cause a native crash.

If MMFF94/MMFF94s setup fails because the molecule contains an element the parameterization doesn't cover (most transition metals), MoleditPy automatically falls back to UFF rather than crashing — you'll typically want to just switch to UFF yourself for such molecules going forward.

## See also

- [User Manual](./User-Manual#52-3d-structure-optimization) — 3D structure optimization in context
- [Tips for 3D editing](./Tips-for-3D-editing)
- [Tips for 2D to 3D conversion](./Tips-for-2D-to-3D-conversion)
- [Installation for Linux](./Installation-for-Linux) — why GAFF/Ghemical aren't available there

## Illustrated controls

![Constrained Optimization: MMFF94s and dihedral target](images/constrained-optimization.png)

This is a separate ethane (C2H6) example with an H–C–C–H dihedral target of 0°. Force-field choice and geometric restraints are separate settings. Follow [example 2 in the 3D editing guide](./Tips-for-3D-editing) to create and inspect that molecule.
