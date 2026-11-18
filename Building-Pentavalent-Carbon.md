# Building a pentavalent carbon

[Home](./Home) · [Quick start](./Quick-Start) · [3D editing](./Tips-for-3D-editing) · [日本語](./Building-Pentavalent-Carbon-JP)

Some structures you want to send to a quantum-chemistry program have a carbon
with five bonds: an S<sub>N</sub>2 transition state such as
[Cl···CH<sub>3</sub>···Cl]<sup>−</sup>, or a non-classical cation such as
CH<sub>5</sub><sup>+</sup>. You can draw one in the 2D editor, but **Convert 2D
to 3D** cannot turn it into 3D, because the conversion goes through RDKit and
RDKit refuses a carbon with five bonds.

The way around this is to never ask RDKit to convert the five-bond carbon. Build
the pieces as ordinary molecules, convert those, and make the fifth bond in 3D.

## Plugins used

All are official plugins; install them with the Plugin Installer
(**Plugin > Plugin Installer...**, see [Install and manage plugins](./Using-Plugins)).

| Plugin | Menu | Used for |
| --- | --- | --- |
| Bond Editor | **3D Edit > Bond Editor...** | adding the fifth bond in the 3D view; **Adjust H** |
| Charge Editor | **3D Edit > Charge Editor...** | checking the total charge and multiplicity |
| PMEFF Plugin | an optimization method, **PMEFF (v…)** | optimizing a structure RDKit's force fields reject |
| XYZ Editor (optional) | **3D Edit > XYZ Editor...** | typing exact coordinates, adding a lone atom, **Adjust H** on chosen atoms only |

## Step by step

The example is the S<sub>N</sub>2 transition state
[Cl···CH<sub>3</sub>···Cl]<sup>−</sup>.

1. **Draw the pieces as separate molecules.** In the 2D editor, draw chloromethane
   (CH<sub>3</sub>Cl) and, next to it but not bonded to it, a chloride ion
   (Cl with charge −1). Each one is a normal molecule, so RDKit accepts both.
2. **Convert 2D to 3D.** Both molecules get 3D coordinates in the same scene.
3. **Put them where the bond will go.** Use **3D Edit > Move Group...** to drag
   the chloride to the far side of the carbon from the existing chlorine.
   It does not need to be exact; the optimization does the rest. To place it
   by numbers instead, open **3D Edit > XYZ Editor...**, type the chloride's
   X, Y, Z (for example about 2.4 Å from the carbon, on the line through the
   carbon opposite the existing chlorine) and press **Apply to View**. Apply
   changes only coordinates and keeps the bonds the molecule already has.
4. **Add the fifth bond.** Open **3D Edit > Bond Editor...**, turn on
   **Interactive mode**, set **3D click** to **Create bond** and
   **New bond type** to **Single**, then click the carbon and then the chloride.
   The carbon now has five bonds. RDKit cannot sanitize it, but the Bond Editor
   keeps the bond anyway.
5. **Adjust hydrogens, if a piece needs it.** **Adjust H** removes hydrogens
   from any atom that has more bonds than it normally allows, and adds missing
   ones. Use it when joining pieces left another atom with a hydrogen too many.
   Now that the carbon has five bonds, Adjust H would also remove one of *its*
   hydrogens, so limit it to the atoms that need fixing: open the XYZ Editor,
   select those atoms' rows, leave the five-bond carbon out, and press
   **Adjust H** there. With rows selected it works on those atoms only. (The
   Bond Editor's **Adjust H**, or the XYZ Editor's with nothing selected, works
   on every atom; use those only before step 4.) In this example no adjustment
   is needed: CH<sub>3</sub>Cl already has the three hydrogens the transition
   state needs.
6. **Check the charge.** Open **3D Edit > Charge Editor...** and read the total
   charge and multiplicity at the top: here **−1** and **1**. A quantum-chemistry
   program only reads the total, so it does not matter which atom the editor
   shows the −1 on. If the total is wrong, fix it in the table.
7. **Optimize with PMEFF.** In **Settings > 3D Optimization Settings**, choose
   **PMEFF (v…)**, then run **Optimize 3D** (`Ctrl+L`). Right-clicking
   **Optimize 3D** runs PMEFF once without changing your default. PMEFF builds its own description
   of the molecule from the bonds and does not run RDKit's valence check, so it
   optimizes the five-bond carbon. For this example the two C–Cl bonds come out
   the same length, as expected for the symmetric transition state.
8. **Use the result.** Save the project, and export coordinates (for example
   XYZ, or **Save as XYZ...** in the XYZ Editor) or build an input file with an
   input-generator plugin. The PMEFF
   geometry is a starting point for the transition-state search, not the
   result.

> **Do not run Convert 2D to 3D again** after step 4. The fifth bond exists only
> in the 3D structure; converting again rebuilds 3D from the 2D drawing, which
> does not have it.

The fifth bond is not needed for the DFT calculation itself. A
quantum-chemistry program reads only the elements and coordinates (plus the
charge and multiplicity); bonds are not part of its input. You can place the
chloride, skip step 4 and export the coordinates directly. Without the bond
there is nothing to optimize with, though: PMEFF would not hold the chloride at
bonding distance, so skip step 7 as well. The geometry you send is then the one
you placed by hand, which is fine as the starting guess for a transition-state
search that refines it anyway. The bond is what makes PMEFF's pre-optimization
possible, and what the 3D view draws.

A cation such as CH<sub>5</sub><sup>+</sup> is built the same way from pieces
RDKit accepts: for example a methyl cation (C with charge +1) and H<sub>2</sub>,
bonding the carbon to the hydrogen atoms in step 4. A single extra atom can
also be added in the XYZ Editor (**Add Atom**, type its symbol and
coordinates, **Apply to View**); a new atom has no bonds, so bond it with the
Bond Editor afterwards.

## Why RDKit refuses it

### What the editor allows

The 2D editor does not hard-block bonds that exceed an atom's typical valence.
You can draw a fifth bond onto a carbon, and file imports (for example XYZ) can
bring such atoms in. The project file keeps them, and the structure can be
saved and reopened as drawn.

One exception: template placement. When fusing a ring template onto existing
atoms would give an atom a fifth bond, the template's bond orders are lowered
instead, so templates never create a hypervalent atom.

### How the editor flags them

Atoms over the editor's own limits are marked as chemistry problems in the 2D
view, with a "chemistry problems found" message in the status bar. The limits
are total bond order, per element:

| Element | Maximum total bond order | Notes |
| --- | --- | --- |
| C | 4 | checked at any formal charge |
| N | 3 | neutral atoms only |
| O | 2 | neutral atoms only |
| H | 1 | checked at any formal charge |
| F, Cl, Br, I | 1 | neutral atoms only |

Elements not listed are not checked by this table. RDKit validation, when
available, is the primary check; this table is the fallback used when it is
not.

### What RDKit does with them

RDKit's valence model fixes carbon's permitted explicit valence at 4.
Sanitization rejects a carbon with five bonds regardless of formal charge:

```
Explicit valence for atom # 0 C, 5, is greater than permitted
```

This includes CH<sub>5</sub><sup>+</sup> (methanium): the +1 charge does not
raise the limit, and the SMILES `[CH5+]` does not parse. Anything in MoleditPy
that goes through RDKit — 2D-to-3D conversion, SMILES export, RDKit's MMFF and
UFF optimization — therefore fails for such a structure. That is why the steps
above convert only ordinary molecules and optimize with PMEFF.

Turning sanitization off does not rescue 3D embedding (checked with RDKit
2026.09.2):

- An unsanitized molecule fails inside `EmbedMolecule` with a pre-condition
  violation, because the implicit-valence property cache has not been computed.
- Sanitizing with the valence step skipped, or computing the property cache
  with `strict=False`, does not help either: embedding recomputes the cache
  strictly and raises the same valence error.

So within RDKit a pentavalent carbon can be *held* (an unsanitized `Mol`) but
not *used*: no embedding, and tools that sanitize reject it.

### Why RDKit is built this way

The strict table catches drawing errors early: in everyday organic chemistry a
five-bond carbon is almost always a mistake, not methanium. The genuinely
non-classical cases (CH<sub>5</sub><sup>+</sup>, three-center two-electron
bonds such as the norbornyl cation) are outside RDKit's two-center
two-electron bonding model altogether, so relaxing the valence table would not
represent them faithfully either.

Quantum-chemistry programs do not consult a valence table: an XYZ file with a
pentavalent carbon is a valid input there, which is where such species belong.

## Related pages

- [Measurements, editing, and constraints](./Tips-for-3D-editing)
- [Choose a force field](./Tips-for-force-field-selection-in-3D-optimization)
- [Install and manage plugins](./Using-Plugins)
