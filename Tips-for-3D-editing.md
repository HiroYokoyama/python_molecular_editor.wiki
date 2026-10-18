# Tips for 3D editing

[Home](./Home) · [Quick start](./Quick-Start) · [Illustrated tutorial](./Your-First-Molecule) · [日本語](./Tips-for-3D-editing-JP)


## On this page

- [Measure before editing](#measure-before-editing)
- [Optimize around a target dihedral](#optimize-around-a-target-dihedral)
- [Why a dragged conformation relaxes back](#why-a-dragged-conformation-relaxes-back)
- [A more reliable alternative: constrained optimization](#a-more-reliable-alternative-constrained-optimization)
- [Other relevant 3D editing tools](#other-relevant-3d-editing-tools)
- [See also](#see-also)

## Measure before editing

**Example 1: measuring benzene.** The image below picks H–C–C–H in order.

First use **3D Select** and pick 2, 3, or 4 atoms in order to inspect the distance, angle, or dihedral. Selection order defines the geometry. Save a project before dragging so you can compare with the starting structure.

![Four-atom distance, angle, and dihedral measurement](images/tutorial-benzene-dihedral.png)

*The numbered picks define the measured geometry; this is not a constraint yet.*

## Optimize around a target dihedral

**Example 2: constrained ethane.** This is a separate example. Save the benzene work, start a new document, import `CC` with **File > Import > SMILES...** to create ethane (C2H6), and run **Convert 2D to 3D**. The image shows this ethane with an H–C–C–H dihedral target of 0°.

1. Open **3D Edit > Constrained Optimization...**.
2. Pick four atoms in the 3D view in order and click **Add Constraint**. Initially this records the current dihedral.
3. Double-click **Value** in the table to enter your target. Distances use Å; angles and dihedrals use degrees.
4. Choose a force field and click **Optimize**. Inspect the achieved angle and any distortion elsewhere afterward.
5. Remove unwanted rows with **Remove Selected**. A later unconstrained optimization may return to a different conformation.

![Ethane with a dihedral constraint at zero degrees in the optimization table](images/constrained-optimization.png)

*This example restrains an ethane dihedral to 0°. It illustrates the controls, not a recommended stable ethane conformation. The finite force constant means the achieved value should be checked.*

![3D Scene settings with real-time drag and stereo check options](images/settings-3d-scene.png)

*Real-time 3D Drag affects display updates. Stereo checks help detect configuration changes after geometry operations.*

When you drag an atom in the 3D view to change a molecule's conformation and then optimize it, the structure sometimes snaps right back to where it started. This page explains why, and how to make a conformational change stick.

## Why a dragged conformation relaxes back

An ordinary force-field optimization lowers energy locally. If a manually dragged geometry is high in energy, optimization can return toward the previous conformation. Moving a terminal atom or an entire fragment can change the starting geometry, but does not guarantee that a desired conformation will be retained.

Use a constraint when you need to hold a torsion, then measure the achieved value. A cyclohexane boat, for example, may relax to another conformation after restraints are removed. One optimization is not a conformer search or proof of the global energy minimum.

## A more reliable alternative: constrained optimization

If dragging a terminal atom still doesn't produce a stable result (e.g. the ring keeps relaxing back, or the conformation you want is a higher-energy state that the optimizer actively avoids), use **3D Edit > Constrained Optimization...** instead of the plain **Optimize 3D** button.

1.  Open the dialog and select the atoms defining the geometry you want to hold (2 atoms for a distance, 3 for an angle, 4 for a dihedral).
2.  Click **Add Constraint** to lock in that value.
3.  Run **Optimize** — the force field will relax every other degree of freedom while keeping your chosen distances/angles/dihedrals fixed.

This lets you *force* a specific dihedral angle (e.g. to hold a ring in boat form, or set a torsion for a rotamer scan) instead of relying on the optimizer landing there by chance. See [5.8. Constrained Optimization](./User-Manual#58-constrained-optimization) in the User Manual for the full dialog reference.

## Other relevant 3D editing tools

- **3D Edit > Move Selected Atoms... / Move Group...** — useful for moving/rotating a whole fragment (e.g. a substituent) into place before optimizing, rather than dragging individual atoms one at a time. **Move Group** in particular lets you left-drag a connected fragment (translate) or right-drag it (rotate about its own center of mass), which is often a gentler way to seed a new conformation than single-atom dragging.
- **Real-time 3D Drag setting** (**Settings > Settings... >** Scene tab) — with this on (the default for molecules ≤ 300 atoms), the structure redraws continuously as you drag, making it easier to see when you've pulled an atom far enough into a new energy well. For very large structures this is automatically disabled (updates apply only on mouse release) since per-frame redraws would be slower than the drag itself.
- **Alt key** — hold `Alt` in the 3D view to temporarily enter 3D Drag mode without toggling the toolbar button, handy for a quick one-off nudge.

## See also

- [User Manual](./User-Manual#56-3d-editing-function-3d-drag-mode--alt-key) — the 3D editing and constrained optimization sections in full
- [Tips for force field selection in 3D optimization](./Tips-for-force-field-selection-in-3D-optimization)
- [Tips for 2D to 3D conversion](./Tips-for-2D-to-3D-conversion)
