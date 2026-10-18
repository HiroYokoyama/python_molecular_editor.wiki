# Tips for 2D to 3D conversion

[Home](./Home) · [Quick start](./Quick-Start) · [Illustrated tutorial](./Your-First-Molecule) · [日本語](./Tips-for-2D-to-3D-conversion-JP)


## On this page

- [A practical conversion sequence](#a-practical-conversion-sequence)
- [3D structure generation methods](#3d-structure-generation-methods)
- [Post-generation structure adjustment](#post-generation-structure-adjustment)
- [See also](#see-also)

## A practical conversion sequence

1. Check elements, bond orders, charges, R/S, and E/Z in the 2D drawing.
2. Use **Convert 2D to 3D** (`Ctrl+K`) and wait for the completion status.
3. Rotate the model and inspect overlaps, unusual bonds, and stereochemistry warnings.
4. If needed, **Optimize 3D** (`Ctrl+L`) relaxes the existing coordinates. Re-conversion can replace manual 3D edits.

![Benzene after RDKit 3D conversion](images/tutorial-benzene-3d.png)

*A completed benzene conversion. The 2D drawing and 3D model serve different editing purposes.*

[For a separate chiral-molecule example, see the stereochemistry guide.](./Stereochemistry)

MoleditPy provides several ways to generate a 3D structure from a 2D drawing, and to refine it afterward. This page helps you choose between them.

## 3D structure generation methods

MoleditPy supports multiple external libraries (backends) to generate 3D structures. The choice of library impacts the processing speed and the accuracy of the resulting structure.

### Overview

| Library | Processing Speed | Structural Accuracy | Key Features |
| :--- | :--- | :--- | :--- |
| **RDKit** | Slower (esp. for strained molecules) | Relatively Accurate | Generates chemically plausible initial structures based on Distance Geometry. |
| **Direct Method** | Instantaneous | Depends on 2D Drawing | Bypasses 3D embedding. Uses 2D (X,Y) coordinates directly. |

Choose RDKit, Direct, or Fallback from **Settings > 3D Conversion**. Fallback tries RDKit and then Direct. Direct is useful when embedding repeatedly fails, followed by optimization when suitable parameters are available.

> MoleditPy 5 uses the same `moleditpy` package on Windows, macOS, and Linux. It supports Python 3.9–3.14 and uses PySide6-Essentials. Open Babel is not a core dependency or bundled library. For an existing Linux installation, remove `moleditpy-linux` and `openbabel-wheel` before installing the unified package. Core conversion uses RDKit with Direct fallback; additional optimizer engines require separate plugins.

---

### RDKit

RDKit is a powerful cheminformatics library for generating high-quality 3D coordinates.

* **Pros**:
    * Excels at generating **relatively accurate conformations** that are chemically plausible, using methods like Distance Geometry.
* **Cons**:
    * It is computationally more expensive, meaning it tends to be **slower** when generating 3D structures, especially for **large molecules or complex ring systems**.

---

### Direct method (2D coordinate transfer)

This method is not a generation algorithm; it directly transfers the 2D drawing coordinates into the 3D viewer.

* **What it does**: This method **bypasses all 3D embedding algorithms**. It takes the (X, Y) coordinates from the 2D editor canvas, sets the Z-coordinate to 0 for all atoms, and adds hydrogens.
* **Pros**:
    * **Instantaneous** processing speed.
    * Gives the user **total control** over the 3D layout by preserving the exact 2D drawing.
* **Cons**:
    * The resulting structure is "flat" (planar) and possesses **no inherent chemical or stereochemical realism** (e.g., tetrahedral carbons will be flat).
* **Primary Use Cases**:
    * This method is **extremely powerful for complex structures** where standard 2D-to-3D embedding algorithms often fail.

---

## Post-generation structure adjustment

After generating a 3D structure algorithmically, or after modifying it manually, structural adjustments may be necessary.

### Manual adjustment (3D drag)

This feature allows the user to intuitively modify the 3D structure using mouse operations.

* **How to use**: Select a specific atom in the 3D viewer and drag it with the mouse to freely change its position (and that of connected parts).
* **Primary Use Cases**:
    * When you want to change a specific dihedral angle to a desired value.
    * When you want to intentionally create a specific conformation (e.g., a high-energy state) that is difficult to achieve via automated algorithms.
* **Caution**:
    * Manual dragging forcibly moves atoms **without regard for chemical plausibility** (i.e., standard bond lengths and angles).
    * As a result, the structure after a drag operation is often in a **distorted or strained state**, with unnaturally stretched bonds or atoms that are too close together.

---

### Re-optimization (cleanup)

This feature automatically corrects distorted structures (from manual dragging) or initial structures (from Direct coordinate transfer) into a chemically more plausible state.

* **Purpose**:
    * To correct unnatural bond lengths and angles to their standard values.
    * To resolve unnecessary atomic clashes (atoms being too close).
    * To adjust the structure so that the molecule's overall energy approaches a more stable state.
* **When to Run**:
    1.  **After manual 3D dragging**: This is essential to resolve the structural strain introduced by the drag operation.
    2.  **After transferring coordinates with Direct**: This is strongly recommended to obtain an energetically stable and realistic structure.
* **Mechanism**:
    * It uses a **Force Field** (such as MMFF94 or UFF) to recalculate the coordinates of each atom, minimizing the molecule's overall potential energy. This process relieves strain and moves the structure toward a stable conformation.

## See also

- [User Manual](./User-Manual#51-2d-to-3d-conversion) — the 2D-to-3D conversion and optimization sections in full
- [Tips for 3D editing](./Tips-for-3D-editing)
- [Force Field Selection: MMFF vs. UFF](./Tips-for-force-field-selection-in-3D-optimization)
- [Installation for Linux](./Installation-for-Linux) — why only RDKit/Direct are available there
