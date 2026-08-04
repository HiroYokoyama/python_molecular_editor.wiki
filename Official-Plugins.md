# Official Plugins

This page catalogues every plugin in MoleditPy's official collection — [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins), whose `REGISTRY/plugins.json` is the authoritative index read by both the in-browser [Plugin Explorer](https://hiroyokoyama.github.io/moleditpy-plugins/explorer/) and the **Plugin Installer** plugin. See [Using Plugins](./Using-Plugins) for how to install any of these.

Six of the larger plugins have their own dedicated walkthrough page, linked from their entry below:

- [ORCA Input Generator Pro](./Plugin-ORCA-Input-Generator-Pro)
- [ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer)
- [PySCF Calculator](./Plugin-PySCF-Calculator)
- [Gaussian Input Generator Pro](./Plugin-Gaussian-Input-Generator-Pro)
- [CIF Viewer](./Plugin-CIF-Viewer)
- [PMEFF](./Plugin-PMEFF)

Unless noted otherwise, every plugin below supports Windows, macOS, Linux, and WSL, and Python `>=3.9, <3.15`, and is authored by HiroYokoyama.

-----

## Summary table

| Plugin | Category | Version | Menu location | Notes |
| :--- | :--- | :--- | :--- | :--- |
| [Paste XYZ](#paste-xyz) | File | 2026.07.31 | `File ▸ Paste XYZ...` | |
| [Paste from ChemDraw](#paste-from-chemdraw) | File | 2026.07.31 | `Edit ▸ Paste from ChemDraw` | Ctrl+Shift+V |
| [OpenBabel Conversion Tool](#openbabel-conversion-tool) | File | 2026.07.31 | fallback file importer + `Export ▸ Export via OpenBabel...` | |
| [Cube File Viewer](#cube-file-viewer) | File | 2026.07.31 | `.cube`/`.cub` file opener | |
| [Cube File Viewer Advanced](#cube-file-viewer-advanced) | File | 2026.07.31 | `.cube`/`.cub` file opener | PBR/SSAO rendering |
| [Mapped Cube Viewer](#mapped-cube-viewer) | File, Analysis | 2026.07.31 | Plugins menu (legacy) | maps one cube onto another's isosurface |
| [Orbital Comparator](#orbital-comparator) | Analysis, Visualization | 2026.07.31 | Plugins menu (legacy) | up to 4 cubes at once |
| [Encrypted Project](#encrypted-project) | File | 2026.07.30 | `.pmeenc` opener + `Export ▸ Export Encrypted (.pmeenc)...` | AES-128 |
| [Gaussian FCHK Loader](#gaussian-fchk-loader) | File, DFT | 2026.06.26 | `.fchk`/`.fck`/`.fch` opener (dispatcher) | no menu entry |
| [Gaussian Freq Analyzer](#gaussian-freq-analyzer) | Analysis, DFT, File | 2026.07.31 | `.fchk` opener (via FCHK Loader) | IR + normal modes |
| [Gaussian MO Analyzer](#gaussian-mo-analyzer) | Analysis, DFT, File, Visualization | 2026.08.01 | `.fchk` opener | ships as a zip package |
| [ORCA Freq Analyzer](#orca-freq-analyzer) | Analysis, DFT, File | 2026.08.01 | `.out`/`.log` opener | IR + normal modes |
| [Blender Export](#blender-export) | File, Visualization | 2026.07.31 | `Export ▸ Export to Blender Script...` | plain bpy script |
| [POV-Ray Export](#pov-ray-export) | File, Visualization | 2026.07.31 | `Export ▸ Export to POV-Ray Scene...` | |
| [xTB Optimizer](#xtb-optimizer) | Optimization | 2026.07.31 | `3D Edit ▸ xTB Optimizer…` | GFN2/GFN1-xTB via tblite |
| [All-Trans Optimizer](#all-trans-optimizer) | Optimization | 2026.07.30 | `3D Edit ▸ All-Trans Optimizer` | |
| [Complex Molecule Untangler](#complex-molecule-untangler) | Optimization | 2026.07.31 | Plugins menu (legacy) | Monte Carlo declash |
| [Conformational Search](#conformational-search) | Optimization | 2026.07.29 | `3D Edit ▸ Conformational Search...` | ETKDG sampling |
| [Step Optimizer](#step-optimizer) | Optimization | 2026.07.30 | `3D Edit ▸ Step Optimizer...` | live per-step animation |
| [PMEFF](./Plugin-PMEFF) | Optimization | 1.4.0 | selectable Optimize 3D method + `Analysis`/`Settings`/`3D Edit` | full periodic table FF — **[full page](./Plugin-PMEFF)** |
| [Symmetry Analyzer](#symmetry-analyzer) | Analysis | 2026.07.31 | `3D Edit ▸ Symmetrize...` | point group + symmetrization |
| [Compound Info Report](#compound-info-report) | Analysis | 2026.07.31 | `Analysis ▸ Compound Info Report...` | |
| [MS Spectrum Simulation Neo](#ms-spectrum-simulation-neo) | Analysis | 2026.07.31 | Analysis menu (`add_analysis_tool`) | |
| [Molecule Comparator](#molecule-comparator) | Analysis, Visualization | 2026.07.31 | Plugins menu (legacy) | multi-molecule RMSD/align |
| [Atom Colorizer](#atom-colorizer) | Utility, Visualization | 2026.07.31 | Plugins menu (legacy) | |
| [Bond Colorizer](#bond-colorizer) | Utility, Visualization | 2026.07.31 | Plugins menu (legacy) | |
| [VDW Radii Overlay](#vdw-radii-overlay) | Visualization | 2026.07.31 | 3D style selector | merged VDW surface |
| [Vector Viewer](#vector-viewer) | Utility, Visualization | 2026.07.31 | Plugins menu (legacy) | e.g. dipole moment |
| [Advanced Rendering](#advanced-rendering) | Visualization | 2026.07.31 | `Settings ▸ Advanced Graphics Settings` + 3D styles | lighting/SSAO/EDL/PBR |
| [High Resolution Imager](#high-resolution-imager) | Utility, Visualization | 2026.06.27 | `Export ▸ High Resolution Screenshot...` | |
| [Dark Mode Theme](#dark-mode-theme) | Visualization | 2026.06.26 | none — applies automatically | `autorun()` |
| [MOPAC Input Generator](#quantum-chemistry-input-generators) | DFT, Generator | 2026.07.31 | Plugins menu (legacy) | |
| [GAMESS Input Generator](#quantum-chemistry-input-generators) | DFT, Generator | 2026.07.31 | Plugins menu (legacy) | |
| [PySCF Input Generator](#quantum-chemistry-input-generators) | DFT, Generator, Utility | 2026.07.31 | Plugins menu (legacy) | |
| [Psi4 Input Generator](#quantum-chemistry-input-generators) | DFT, Generator | 2026.07.31 | Plugins menu (legacy) | |
| [NWChem Input Generator](#quantum-chemistry-input-generators) | DFT, Generator | 2026.07.31 | Plugins menu (legacy) | |
| [ORCA xyz2inp GUI](#orca-xyz2inp-gui) | DFT, File, Generator | 2026.04.11 | Plugins menu (legacy) | XYZ + templates |
| [ORCA Input Generator Pro](./Plugin-ORCA-Input-Generator-Pro) | DFT, Generator | 3.4.4 | `Export ▸ ORCA Input...` | **[full page](./Plugin-ORCA-Input-Generator-Pro)** |
| [ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer) | Analysis, DFT, File | 3.13.3 | `.out` opener + `Extensions ▸ ORCA Result Analyzer` | **[full page](./Plugin-ORCA-Result-Analyzer)** |
| [Gaussian Input Generator Pro](./Plugin-Gaussian-Input-Generator-Pro) | File, Generator | 1.1.2 | `Export ▸ Gaussian Input...` | **[full page](./Plugin-Gaussian-Input-Generator-Pro)** |
| [PySCF Calculator](./Plugin-PySCF-Calculator) | DFT, Optimization, Visualization | 3.3.2 | `Extensions ▸ PySCF Calculator...` | macOS/Linux/WSL only — **[full page](./Plugin-PySCF-Calculator)** |
| [CIF Viewer](./Plugin-CIF-Viewer) | File | 1.3.0 | `View ▸ CIF Viewer Panel` + `.cif` opener | **[full page](./Plugin-CIF-Viewer)** |
| [Metadata Saver](#metadata-saver) | Utility | 2026.07.31 | `Settings ▸ Metadata Saver...` | debug/trace metadata |
| [Settings Saver](#settings-saver) | Utility | 2026.07.31 | `Settings ▸ Presets...` | |
| [Structural Updater](#structural-updater) | Utility | 2026.07.31 | `Settings ▸ Structural Updater...` | |
| [Dummy Atom Mode](#dummy-atom-mode) | Utility | 2026.07.30 | 2D editor toolbar toggle | `*` placeholder atoms |
| [Plugin Installer](#plugin-installer) | Utility | 2026.07.31 | `Plugin ▸ Plugin Installer...` | |
| [Python Console](#python-console) | Utility | 2026.06.27 | Plugins menu (legacy) | `mw`/`mol` bound |
| [XYZ Editor](#xyz-editor) | Utility, Visualization | 2026.07.31 | `3D Edit ▸ XYZ Editor...` | |
| [Bond Editor](#bond-editor) | Utility | 2026.07.31 | `3D Edit ▸ Bond Editor...` | |
| [Charge Editor](#charge-editor) | Utility | 2026.07.31 | `3D Edit ▸ Charge Editor...` | |
| [PubChem Name Resolver](#pubchem-name-resolver) | Utility | 2026.07.11 | Plugins menu (legacy) | |
| [PubChem Structure Identifier](#pubchem-structure-identifier) | Utility | 2026.07.31 | Plugins menu (legacy) | |
| [Chat with Molecule Neo (Gemini)](#chat-with-molecule-neo-family) | AI | 2026.07.31 | Plugins menu (legacy) | |
| [Chat with Molecule Neo (ChatGPT)](#chat-with-molecule-neo-family) | AI | 2026.07.31 | Plugins menu (legacy) | |
| [Chat with Molecule Neo (Local)](#chat-with-molecule-neo-family) | AI | 2026.07.31 | Plugins menu (legacy) | local OpenAI-compatible server |
| [MCP Server](#mcp-server) | AI | 1.5.2 | background service | Model Context Protocol |
| [NICS Placer](#nics-placer) | Analysis, DFT | 2.2.0 | `3D Edit ▸ NICS Placer...` / `NICS Grid (2D, 3D)...` | |
| [ORCA NICS Analyzer](#orca-nics-analyzer-hidden-entry) | Analysis, Visualization | 0.2.0 | `Analysis ▸ ORCA NICS Analyzer...` | hidden registry entry — see note |
| [Molibrary Browser](#molibrary-browser) | File | 1.1.0 | — | intranet chem database client |
| [Rotation Giffer](#rotation-giffer) | File | 1.3.2 | `Export ▸ Generate Rotation GIF...` | |
| [Auto Rotator](#auto-rotator) | Visualization | 1.0.0 | `View ▸ Auto Rotator...` | live camera spin |
| [3D Molecule on 2D](#3d-molecule-on-2d) | File, Visualization | 3.1.4 | `Settings ▸ 3D Molecule on 2D...` | depth cues on the 2D canvas |
| [Reaction Sketcher](#reaction-sketcher) | File, Utility, Visualization | 3.3.8 | 2D-canvas toolbar | reaction drawing tools |
| [DECIMER Image Importer](#decimer-image-importer) | File, Visualization | 1.0.1 | `File ▸ Import from Image (DECIMER)...` | |
| [Blender Export Pro](#blender-export-pro) | Visualization | 1.0.2 | `Extensions ▸ Blender Export Pro...` | 36 stylized presets |
| [NMR Predictor (nmrshiftdb2)](#nmr-predictor-nmrshiftdb2) | Analysis | 2.4.0 | `Analysis ▸ NMR Prediction (nmrshiftdb2)` | requires a JRE |
| [Strain Homodesmotic Reaction Generator](#strain-homodesmotic-reaction-generator) | DFT | 0.7.0 | Analysis menu (`add_analysis_tool`) | |

-----

## File / Import & export

### Paste XYZ

Pastes XYZ-format coordinates from the clipboard directly into a new 3D molecule. No dependencies. Menu: `File ▸ Paste XYZ...`.

### Paste from ChemDraw

Parses ChemDraw's clipboard data format (MDLCT/MDLSK) so structures copied from ChemDraw paste straight into MoleditPy. Developed against ChemDraw 25.5. Dependency: RDKit. Menu: `Edit ▸ Paste from ChemDraw` (Ctrl+Shift+V).

### OpenBabel Conversion Tool

Registers as a low-priority fallback file importer (`register_file_opener(..., priority=-1)`) for any format Open Babel understands, with multi-molecule import support, plus an `Export ▸ Export via OpenBabel...` action. Dependency: `openbabel-wheel`.

### Cube File Viewer

Visualizes Gaussian Cube files (orbitals, densities, and other volumetric data). Registers `.cube`/`.cub` as a file opener — no menu entry, just open or drag in a cube file. Dependencies: RDKit, PyVista, NumPy.

### Cube File Viewer Advanced

The same cube-visualization role as the basic viewer, but rendered with the same PBR/SSAO/other post-processing pipeline as Advanced Rendering. Also a `.cube`/`.cub` file opener. Dependencies: RDKit, PyVista, NumPy, PyQt6.

### Mapped Cube Viewer

Maps a scalar property from one cube file (e.g. ESP) onto an isosurface generated from a second cube file (e.g. electron density) — the classic "ESP-mapped density surface" plot. Legacy `run(mw)` plugin, auto-registered in the **Plugins** menu. Dependencies: NumPy, PyVista, PyQt6, RDKit.

### Orbital Comparator

Loads and compares up to four `.cube` files side by side — each with its own colors, isovalue, opacity, and rendering style. Legacy `run(mw)` plugin (Plugins menu) that also conditionally registers a cube file opener. Dependencies: PyQt6, NumPy, PyVista.

### Encrypted Project

Saves molecular/project data with AES-128 password protection into a `.pmeenc` file — registers both a `.pmeenc` file opener and an `Export ▸ Export Encrypted (.pmeenc)...` action. Dependency: `cryptography`.

### Gaussian FCHK Loader

A smart dispatcher, not a viewer in its own right: it registers `.fchk`/`.fch`/`.fck` as a file opener at high priority (100) and, based on the file's content, hands off to either the Gaussian Freq Analyzer or the Gaussian MO Analyzer. No menu entry. Dependency: PyQt6.

### Gaussian Freq Analyzer

Analyzes vibrational frequencies from Gaussian FCHK files: an IR spectrum view, animated normal modes, and GIF export of the animation. Opens via the `.fchk` file association (through the FCHK Loader above) or the legacy Plugins-menu entry; its own direct menu action is disabled in favor of that dispatch. Dependencies: RDKit, PyQt6, NumPy, Pillow.

### Gaussian MO Analyzer

Visualizes molecular orbitals from Gaussian FCHK files by generating Cube files on the fly. Supports S, P, D, F, and spherical G shells — and, notably, **rejects** files whose basis functions it cannot render exactly rather than silently showing an incorrect surface. Ships as a multi-file zip package (`gaussian_fchk_mo_analyzer/`), unlike most bundled plugins' single `.py` file. Registers `.fchk`/`.fch`/`.fck` (priority 10) plus a drag-and-drop handler. Dependencies: RDKit, NumPy, PyVista, PyQt6.

### ORCA Freq Analyzer

The ORCA-output counterpart to Gaussian Freq Analyzer: IR spectrum, animated normal modes, GIF export, from an ORCA `.out`/`.log` file. Dependencies: RDKit, PyQt6, NumPy, Pillow.

### Blender Export

Exports the current molecule as a plain Blender Python (`bpy`) script that recreates the 3D scene when run inside Blender — no Blender installation needed on the MoleditPy machine itself. `Export ▸ Export to Blender Script...`. Dependencies: RDKit, NumPy, PyQt6. (Distinct from the separate, more elaborate **Blender Export Pro**, §"AI-adjacent standalone plugins" below.)

### POV-Ray Export

Exports the current scene as a POV-Ray scene file for professional ray-traced rendering outside MoleditPy. `Export ▸ Export to POV-Ray Scene...`. Dependencies: RDKit, NumPy, PyQt6.

-----

## Optimization

### xTB Optimizer

Geometry optimization using semiempirical xTB methods (GFN2-xTB, GFN1-xTB) via the [tblite](https://github.com/tblite/tblite) package, run on a background thread. `3D Edit ▸ xTB Optimizer…`. Dependencies: `tblite`, `ase`. **Windows note:** install tblite from conda-forge (`mamba install -c conda-forge tblite-python ase`) — PyPI ships no Windows wheel, though the conda-forge channel does, so the plugin is not OS-restricted in the registry.

### All-Trans Optimizer

A purely geometric tool that straightens alkyl chains into their all-trans conformation, without a force-field relaxation. `3D Edit ▸ All-Trans Optimizer`. Dependency: RDKit.

### Complex Molecule Untangler

A Monte Carlo-based tool for resolving steric clashes in complex or roughly-drawn molecules — useful when a structure has been pasted or generated with atoms overlapping. Legacy `run(mw)` (Plugins menu). Dependency: RDKit.

### Conformational Search

Performs RDKit ETKDG-based conformational sampling and energy minimization to find low-energy conformers. `3D Edit ▸ Conformational Search...`. Dependency: RDKit.

### Step Optimizer

An interactive, step-by-step force-field optimizer with live 3D animation of each minimization step, so you can watch the structure relax in real time (and stop early if it looks wrong). `3D Edit ▸ Step Optimizer...`. Dependency: RDKit.

### PMEFF

A self-contained universal force field covering the entire periodic table (Z=1–118) — see the dedicated **[PMEFF plugin page](./Plugin-PMEFF)** for the full term-by-term breakdown, the Metal Geometry Override tool, and its two Analysis-menu diagnostics.

-----

## Analysis

### Symmetry Analyzer

Analyzes molecular point-group symmetry and can symmetrize a structure to its ideal geometry. `3D Edit ▸ Symmetrize...`. Dependencies: RDKit, PyQt6, pymatgen.

### Compound Info Report

Generates a compound information report (properties, adducts, structure) — useful for documenting a synthesized compound. `Analysis ▸ Compound Info Report...`. Dependencies: RDKit, PyQt6.

### MS Spectrum Simulation Neo

Simulates the mass spectrum of the current molecule using RDKit descriptors, with Gaussian peak broadening and interactive zoom/pan. Registered via `add_analysis_tool`, so it lives in the **Analysis** menu. Dependencies: RDKit, NumPy, PyQt6.

### Molecule Comparator

Compares multiple molecules in 3D, computes RMSD, and aligns them — also adds right-click "Export Coordinates as MOL/XYZ" actions. Legacy `run(mw)` (Plugins menu). Dependencies: RDKit, PyQt6.

-----

## Visualization

### Atom Colorizer

Select atoms in the 3D viewer and apply a color, persisted with the project. Legacy `run(mw)` (Plugins menu). Dependencies: NumPy, PyVista, PyQt6.

### Bond Colorizer

The bond equivalent of Atom Colorizer — select bonds by index or atom pair in the 3D viewer and color them. Legacy `run(mw)` (Plugins menu). Dependencies: NumPy, PyVista, PyQt6.

### VDW Radii Overlay

Visualizes Van der Waals radii as a single merged surface overlay (rather than per-atom spheres) using PyVista. Registered as a selectable **3D rendering style**, with no separate menu entry. Dependencies: PyVista, NumPy, PyQt6.

### Vector Viewer

Visualizes vectors attached to the molecule — e.g. the dipole moment — in 3D, with PNG export of the view. Legacy `run(mw)` (Plugins menu). Dependencies: NumPy, PyQt6, PyVista.

### Advanced Rendering

Fine-grained control over scene lighting, shadows, post-processing effects (SSAO, Depth Peeling, EDL), and atom/bond rendering (PBR, Silhouette). Registers several selectable 3D styles plus `Settings ▸ Advanced Graphics Settings`. Dependencies: PyVista, PyQt6, NumPy.

### High Resolution Imager

Captures a high-resolution screenshot of the 3D view at a custom resolution, independent of your monitor's size. `Export ▸ High Resolution Screenshot...`. Dependencies: PyVista, PyQt6.

### Dark Mode Theme

Automatically applies a dark-mode stylesheet to the whole application on load — an `autorun()` plugin with no menu entry at all; just install it and restart. Dependency: PyQt6.

-----

## DFT / Input generators

### Quantum-chemistry input generators

Five plugins share the same design: a legacy `run(mw)` dialog (auto-registered in the **Plugins** menu, no `initialize()`), a common "no molecule loaded" warning guard, and a focus on writing plain input text for one specific QM package. Dependencies: RDKit, PyQt6 for each.

| Plugin | Target package |
| :--- | :--- |
| MOPAC Input Generator | [MOPAC](http://openmopac.net/) semi-empirical calculations |
| GAMESS Input Generator | GAMESS (US) |
| PySCF Input Generator | Generates a standalone PySCF Python script (rather than driving a calculation directly — see [PySCF Calculator](./Plugin-PySCF-Calculator) for that) |
| Psi4 Input Generator | Psi4 |
| NWChem Input Generator | NWChem |

### ORCA xyz2inp GUI

A simpler, older sibling of ORCA Input Generator Pro: generates ORCA input files from XYZ data using templates. Ships from its own repository ([`orca_xyz2inp`](https://github.com/HiroYokoyama/orca_xyz2inp)) rather than `moleditpy-plugins` itself, but its download is listed as a bundled-style plain `.py` file. Legacy `run(mw)` (Plugins menu). Dependencies: RDKit, PyQt6. Compatible back to MoleditPy 3.0.0.

-----

## Utility

### Metadata Saver

Saves debug/trace metadata (timestamp, file path, username, OS info, …) into the `.pmeprj` project file, for debugging and tracing. The plugin's own description warns: do not share project files containing this data with anonymous users. `Settings ▸ Metadata Saver...`. No dependencies.

### Settings Saver

Save, load, and manage settings presets in one unified dialog. `Settings ▸ Presets...`. Dependency: PyQt6.

### Structural Updater

Applies 2D structural edits to the existing 3D conformation without a full re-embedding — useful for small edits (adding a substituent, say) where you don't want to lose the rest of the optimized geometry. `Settings ▸ Structural Updater...`. Dependencies: RDKit, PyQt6.

### Dummy Atom Mode

Adds a dummy-atom (`*`) placement mode to the 2D editor via a toolbar toggle, rather than a menu action. Dependencies: RDKit, PyQt6.

### Plugin Installer

Checks for updates against the official registry, installs new plugins, and allows manual reinstallation — all from inside MoleditPy. `Plugin ▸ Plugin Installer...`. See [Using Plugins §7](./Using-Plugins#7-the-official-plugin-collection) for how it fits into the overall install flow. Dependency: PyQt6.

### Python Console

An interactive Python interpreter embedded in the application, with `mw` (MainWindow) and `mol` (current molecule) bound in its namespace for runtime scripting. Legacy `run(mw)` (Plugins menu). **Has no sandboxing** — it can execute arbitrary code you type. Dependencies: RDKit, PyQt6.

### XYZ Editor

A table-based editor for atom coordinates and element symbols, supporting ghost atoms and adding/deleting atoms directly in the table. `3D Edit ▸ XYZ Editor...`. Dependencies: RDKit, PyQt6.

### Bond Editor

A table-based bond editor: add/delete bonds, change bond order, and set bond length by dragging one side of the bond — plus a 3D pick mode to select an existing bond by clicking it, or create a new one by clicking two atoms in sequence. `3D Edit ▸ Bond Editor...`. Dependencies: RDKit, PyQt6, PyVista, NumPy.

### Charge Editor

A table-based editor for per-atom formal charge and radical electron count. Click atoms in the 3D view to select them, and read off the resulting total charge and spin multiplicity — handy for setting up DFT input correctly. `3D Edit ▸ Charge Editor...`. Dependencies: RDKit, PyQt6, PyVista, NumPy.

### PubChem Name Resolver

Resolves chemical names and identifiers to structures via the PubChem PUG REST API. Legacy `run(mw)` (Plugins menu). Dependencies: `requests`, RDKit.

### PubChem Structure Identifier

Resolves a chemical name and fetches its molecular properties (Name, Formula, Weight) from PubChem. Legacy `run(mw)` (Plugins menu). Dependencies: RDKit, PyQt6.

-----

## AI

### Chat with Molecule Neo family

Three variants of the same tool — chat with an LLM about the currently loaded molecule, with SMILES context automatically injected into the conversation. All three are legacy `run(mw)` plugins (Plugins menu) with no separate menu action, and share dependencies RDKit, PyQt6, `markdown`, `matplotlib`.

| Variant | Backend | Extra dependency |
| :--- | :--- | :--- |
| Chat with Molecule Neo (Gemini) | Google Gemini | `google-genai` |
| Chat with Molecule Neo (ChatGPT) | OpenAI ChatGPT | `openai` |
| Chat with Molecule Neo (Local) | Any local OpenAI-compatible server | `openai` (client library only — no cloud calls to OpenAI itself; note the InChIKey used for the PubChem lookup step is still sent to PubChem, not to your local model) |

### MCP Server

Exposes MoleditPy over the [Model Context Protocol](https://modelcontextprotocol.io/) so AI assistants (Claude Desktop and others) can drive the application directly — file/plugin discovery, molecule inspection, and editing tools. Ships from its own repository ([`moleditpy-mcp_server`](https://github.com/HiroYokoyama/moleditpy-mcp_server)) as a background service rather than a dialog-based plugin. No Python dependencies beyond the host app itself.

-----

## NICS / aromaticity tools

### NICS Placer

Detects rings in the current 3D structure (aromatic and non-aromatic) and places `Bq` ghost atoms at NICS(0)/NICS(1)± probe positions — NICS(1)± uses an SVD best-fit ring plane, with an adjustable probe height for variants like NICS(0.5)/NICS(2). Compatible with ORCA Input Generator Pro via the `custom_symbol` property, so probes carry through into the generated `.inp`. A companion **Grid** mode places a rectangular plane/box of probes for 2D/3D scans. `3D Edit ▸ NICS Placer...` and `3D Edit ▸ NICS Grid (2D, 3D)...`. Dependencies: RDKit, PyQt6.

### ORCA NICS Analyzer (hidden entry)

Reads the ORCA `.out` NMR output produced from NICS Placer's probes: a probe table (NICS(0)/NICS(1), NICS_zz, ring-plane distance, aromatic/antiaromatic classification), a 1D height scan, a 2D contour map, and a 3D ICSS isosurface view, with CSV/PNG/PDF/SVG/Cube export. `Analysis ▸ ORCA NICS Analyzer...`. Required dependencies: PyQt6, NumPy; matplotlib and PyVista are optional (the corresponding tabs degrade gracefully without them).

> **Note:** this registry entry currently has `"visible": false` — unlike the plugins in `plugins/_old/` this is *not* a retired plugin (its `downloadUrl` still points at a live GitHub release, and the repo is actively ahead of the registered version). It simply isn't surfaced in the Plugin Explorer/Installer yet. Its `supported_os` and `supported_python_version` registry fields are also unset (`null`) rather than defaulting to universal support — treat compatibility as unconfirmed until the entry is published.

-----

## Other standalone plugins

### Molibrary Browser

Connects MoleditPy to a local **Molibrary** server — a standalone intranet chemistry structure-and-protocol database — for searching and importing structures. Ships from the [`chem_db_web`](https://github.com/HiroYokoyama/chem_db_web) repository rather than a `moleditpy_*`-named one. Dependencies: RDKit, PyQt6.

### Rotation Giffer

Exports a rotating GIF by orbiting the camera around either global (X/Y/Z) or local view (Roll/Pitch/Yaw) axes, with an inverse-rotation toggle, configurable total angle (10°–3600°), frame count, and FPS, transparent-background export, and SSAA plus adaptive color quantization to avoid GIF color banding. `Export ▸ Generate Rotation GIF...`. Dependencies: PyVista, PyQt6; Pillow is optional but strongly recommended (needed for transparent export and the quantization pipeline).

### Auto Rotator

Continuously spins the 3D viewer by orbiting the camera around a chosen axis — Global X/Y/Z or view-relative Roll/Elevation/Azimuth — at an adjustable, sign-reversible °/s speed, for live presentation (a non-recording companion to Rotation Giffer). `View ▸ Auto Rotator...`. Dependencies: PyVista, PyQt6, NumPy.

### 3D Molecule on 2D

Brings 3D depth cues, rotation, and 3D-aware export into the 2D editor: distance-based depth-fade coloring of 2D atoms/bonds, dragging an atom or bond on the 2D canvas to rotate the whole molecule about its center of gravity, a "Clean Up 3D" smart-sync action (fast realignment if only positions changed, full re-embed if the topology changed), and a `.mol` exporter that preserves the true Z-coordinates instead of flattening them. `Settings ▸ 3D Molecule on 2D...`. Dependencies: RDKit, PyQt6, NumPy.

### Reaction Sketcher

Adds a dedicated 2D reaction-drawing toolset directly on the main canvas: reaction arrows (forward, equilibrium, resonance, retrosynthetic, dashed, no-reaction), curved single/double electron-pushing arrows, text/plus/minus annotations, brackets (square/round/curly) and circles/ellipses, grouping (Ctrl+G/Ctrl+U) and alignment/distribution tools, a typography toolbar with chemistry auto-subscripting (typing `H2O` renders as H₂O), full undo/redo integration, a Shift+Right-Click context menu, and 15° angle snapping (hold Alt to bypass). Dependencies: RDKit, PyQt6.

### DECIMER Image Importer

Predicts a SMILES structure from a PNG/JPG/JPEG chemical-structure drawing using the [DECIMER](https://github.com/Kohulan/DECIMER-Image_Transformer) deep-learning model, running inference on a background thread (typically 10–30 seconds) so the UI stays responsive; drag-and-dropping an image file onto the main window also triggers prediction. `File ▸ Import from Image (DECIMER)...`. Dependencies: `DECIMER` (pulls in TensorFlow) and Pillow — on Windows, install `tensorflow-cpu` *before* DECIMER, and the plugin runs TensorFlow inference in an isolated subprocess to avoid a DLL conflict with PyQt6/PyVista.

### Blender Export Pro

A stylized/deformed Blender exporter with a live 3D preview: a tabbed dialog (Presets, Atoms, Bonds, Deformation, Material, Scene, Export) with 36 bundled presets (Classic Ball-and-Stick, CPK, Cute Cartoon, Glass Sculpture, Claymation, Neon Glow, Chrome Showroom, and more), custom JSON preset save/load, ring-panel and ring-outline rendering (filled hexagon plates or perimeter tubes with per-ring styling), and one-click `bpy` script generation whose preview mirrors what the generated script will produce. `Extensions ▸ Blender Export Pro...`, and also registers a "Blender Export Pro (Preview)" 3D style. No extra Python dependencies — Blender itself is not required on the MoleditPy machine. Distinct from the simpler, bundled **Blender Export** plugin above.

### NMR Predictor (nmrshiftdb2)

Predicts 1H and 13C NMR shifts using the [nmrshiftdb2](https://nmrshiftdb.nmr.uni-koeln.de/) prediction engine, shown as an interactive stick spectrum where hovering a peak or a table row highlights the corresponding atom in the 3D view. `Analysis ▸ NMR Prediction (nmrshiftdb2)`. Dependencies: RDKit, PyVista, NumPy, matplotlib, PyQt6 — **plus a Java Runtime Environment (JRE 8+) on `PATH`**, since the prediction engine itself is the nmrshiftdb2 Java library (bundled `.jar` files), not a Python package. This is the only official plugin with a non-Python runtime requirement.

### Strain Homodesmotic Reaction Generator

Detects bonding environments typical of strained or constrained molecules (ketones, aldehydes, primary/secondary/tertiary amines, extended alkanes) and builds a draft homodesmotic/isodesmic reaction balance via a MILP solve (falls back to simple elemental balancing if SciPy is unavailable), with an interactive colored reaction-equation display, the ability to load a reference species straight back into MoleditPy, and CSV/HTML/TXT export. Registered via `add_analysis_tool` rather than a raw menu path, so it appears in the **Analysis** menu as "Homodesmotic Reaction". Dependencies: NumPy, SciPy. Compatible back to MoleditPy 3.0.0 (an older floor than most other plugins here, which require 4.0.0).

-----

## Retired plugins

The following plugins are frozen in `moleditpy-plugins/plugins/_old/` (registry entries with `"visible": false`, kept only so old download links don't break) and are not part of the active catalogue: Animated XYZ Player, Chat with Molecule (pre-Neo), Gaussian Input Generator, Gaussian Input Generator Neo, Hello World, Hello World Folder Plugin, MS Spectrum Simulation (pre-Neo), ORCA Input Generator, ORCA Input Generator Neo, and Version Checker.

-----

## See also

- [Using Plugins](./Using-Plugins) — installing, managing, and trusting plugins
- [Plugin: ORCA Input Generator Pro](./Plugin-ORCA-Input-Generator-Pro)
- [Plugin: ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer)
- [Plugin: PySCF Calculator](./Plugin-PySCF-Calculator)
- [Plugin: Gaussian Input Generator Pro](./Plugin-Gaussian-Input-Generator-Pro)
- [Plugin: CIF Viewer](./Plugin-CIF-Viewer)
- [Plugin: PMEFF](./Plugin-PMEFF)
