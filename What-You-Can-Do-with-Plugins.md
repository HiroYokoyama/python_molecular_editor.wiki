# What You Can Do with Plugins: Typical Use Cases & Solutions

MoleditPy features an official registry of **78 plugins** spanning quantum chemistry input creation, post-SCF analysis, AI molecular assistants, periodic surface modeling, and publication-grade rendering.

This guide is organized into two parts:
- **Part I: Typical Use Cases & Recommended Workflows** — End-to-end combinations of plugins for common computational and synthetic chemistry tasks.
- **Part II: Complete Problem & Solution Matrix** — A comprehensive breakdown of **all 78 plugins** mapping every specific user goal to its corresponding plugin, based on actual plugin capabilities and UI features.

---

## Part I: Typical Use Cases & Recommended Workflows

### Use Case 1: Preparing and Running DFT Calculations (ORCA / Gaussian / PySCF)
**Scenario**: You sketched a target complex or organic molecule in 2D/3D and need to optimize the geometry, set electronic spin/charge parameters, generate input decks, execute calculations, and analyze the resulting electronic and vibrational properties.

* **Recommended Toolchain**:
  1. **Structure Optimization (Pre-DFT)**:
     - **Default Method (Preferred & Cross-Platform)**: Use MoleditPy's built-in **3D Optimization** (`Ctrl+L` / MMFF94 / UFF / Open Babel). It runs natively out-of-the-box across all platforms (Windows, macOS, Linux) without requiring any additional packages.
     - **Universal Force Field Plugin**: Alternatively, use **`pmeff_plugin`** (universal force field covering all elements $Z=1..118$ with per-term energy decomposition and vibrational minimum verification) when dealing with metal complexes or elements beyond standard force fields, with no external binaries needed.
     - **Semiempirical xTB**: If running on Linux or macOS (or Windows via conda-forge), **`xtb_optimizer`** (GFN2-xTB / GFN1-xTB via `tblite`/`ase`) provides semiempirical quantum-level pre-relaxation. Note that on Windows, `tblite` lacks official PyPI binary wheels and must be installed from conda-forge (`tblite-python`).
  2. **Set Formal Charge & Spin Multiplicity**:
     - **Main App 2D Editor (Default)**: You can set or change formal charges (`+` / `-`) and radical states (`.`) directly on atoms in the main application's 2D canvas using keyboard shortcuts or click operations without needing any plugin.
     - **Optional Table Tool**: If you are working directly in 3D and prefer a spreadsheet view with 3D click picking, **`charge_editor`** can optionally be used to inspect and adjust atom charges/radicals and read off the summed total charge and spin multiplicity ($2S+1$).
  3. **Aromaticity Probes (Optional)**:
     - If planning NICS aromaticity calculations, open **`nics_placer`** to automatically detect aromatic rings and place Bq or H: ghost atoms at NICS(0) ring centroids and NICS(1) probe points (1.0 A above and below ring planes).
  4. **DFT Input Generation**:
     - **ORCA**: Use **`orca_input_generator_pro`** (validates keywords, builds method blocks, configures CPCM/SMD solvents, and handles custom ghost atom symbols) or **`orca_xyz2inp_gui`** for fast template-based inputs.
     - **Gaussian**: Use **`gaussian_input_generator_pro`** (supports multi-job route sections, link0 commands, basis set customization, and solvent models).
     - **PySCF**: Use **`pyscf_input_generator`** for Python runscripts, or run calculations directly inside MoleditPy using **`pyscf_calculator`** (single-point energy, GeomeTRIC geometry optimization, and frequency analysis).
     - **Other QM engines**: Use **`mopac_input_generator`**, **`gamess_input_generator`**, **`psi4_input_generator`**, or **`nwchem_input_generator`**.
  5. **HPC Job Dispatch & Queue Tracking**:
     - Use **`job_manager`** to submit calculations to remote clusters via SSH (SLURM, PBS/Torque, SGE, LSF) or locally, chain dependent jobs, and pull output files back into MoleditPy.
  6. **Post-SCF & Output Analysis**:
     - **Comprehensive ORCA Output Analysis (Recommended)**: Load `.out` files into **`orca_result_analyzer`** for an all-in-one post-processing dashboard covering SCF convergence, orbital energy diagrams (HOMO/LUMO), vibrational IR spectra, TD-DFT UV-Vis absorption, and NMR chemical shielding.
     - **Specialized Vibrational IR & Normal Modes**: Use **`orca_freq_analyzer`** or **`gaussian_freq_analyzer`** to plot harmonic IR spectra, animate 3D vibrational normal modes, and export animated GIFs.
     - **Gaussian Molecular Orbitals**: Load Gaussian FCHK files into **`gaussian_mo_analyzer`** to evaluate basis function coefficients and generate 3D Cube isosurfaces (S, P, D, F, G shells).
     - **Aromaticity Maps**: Load ORCA outputs into **`orca_nics_analyzer`** for 2D NICS contour maps and 3D ICSS isosurfaces.

---

### Use Case 2: Surface Chemistry, Slabs & Periodic DFT (VASP / Quantum ESPRESSO / CP2K)
**Scenario**: You have a crystallographic CIF file of a bulk catalyst or material and want to inspect the crystal structure, cleave a surface slab along specific Miller indices, add vacuum, and generate periodic plane-wave DFT inputs.

* **Recommended Toolchain**:
  1. **Crystal & Unit Cell Inspection**: Open the CIF file using **`cif_viewer`** to render unit cells, supercells ($2\times2\times2$, etc.), and fractional coordinate tables.
  2. **Surface Slab Cleaving**: Open **`slab_builder`** to cut a slab along Miller indices $(hkl)$, specify layer count, vacuum thickness (in $\text{\AA}$), and atomic termination, then export the slab model as a CIF or load it into 3D.
  3. **Periodic Input Preparation**:
     - **VASP**: Open **`vasp_input_generator`** to generate `POSCAR`, `INCAR`, and `KPOINTS` with recommended PAW POTCAR hints.
     - **Quantum ESPRESSO**: Open **`qe_input_generator`** to build `pw.x` input files with automatic vacuum box padding, k-point sampling, and pseudopotential definitions.
     - **CP2K**: Open **`cp2k_input_generator`** to build Quickstep inputs with cell parameters, GTH/MOLOPT pseudopotentials, and OT or diagonalization SCF settings.
  4. **Cluster Execution**: Dispatch the periodic job to your cluster queue using **`job_manager`**.

---

### Use Case 3: Conformational Sampling & Resolving Tangled Chains
**Scenario**: You drew a flexible molecule or long polymer chain that suffers from severe steric overlap, knotted ring junctions, or unnatural folded aliphatic backbones.

* **Recommended Toolchain**:
  1. **Steric Clash Resolution**: Run **`complex_molecule_untangler`** (uses a Monte Carlo clash-resolution algorithm) to push apart overlapping branches and unknot crowded rings.
  2. **Alkyl Chain Straightening**: Apply **`all-trans_optimizer`** to instantly convert aliphatic carbon and heteroatom chains (C, N, O, P, S, Si) into ideal anti-periplanar ($180^\circ$) all-trans zig-zag conformations.
  3. **Conformer Exploration**: Run **`conformational_search`** to sample multiple low-energy rotamers using RDKit with energy filtering and clustering.
  4. **Precise Bond & Coordinate Adjustments**:
     - Open **`bond_editor`** to set exact bond lengths in $\text{\AA}$, modify bond orders, kekulize aromatic bonds, or create bonds by clicking atoms in 3D.
     - Open **`xyz_editor`** to view and edit Cartesian coordinates $(x, y, z)$ in a spreadsheet table, add ghost atoms, or copy coordinates to clipboard.

---

### Use Case 4: Creating Publication Figures, Cover Art & 3D Animations
**Scenario**: You need to produce publication-ready high-resolution ray-traced renderings, stylized artistic figures, or trajectory animations for journal covers, papers, or presentations.

* **Recommended Toolchain**:
  1. **In-App High-DPI Capture**: Enable **`advanced_rendering`** (PBR materials, Screen Space Ambient Occlusion / SSAO, depth peeling for translucent surfaces, eye-dome lighting) and capture up to 8K screenshots with transparent backgrounds using **`high_res_imager`**.
  2. **Camera Bookmarking**: Use **`camera_position_setter`** to align exactly to Cartesian axes ($+X, -X, +Y, -Y, +Z, -Z$) or bookmark camera positions for consistent figures across different molecules.
  3. **Ray-Tracing via Blender**:
     - Standard rendering: Use **`blender_export`** to generate procedural Blender Python scripts (`bpy`).
     - Artistic / Cover Art: Use **`blender_export_pro`** to export stylized models (cartoon, glass, clay, low-poly) with an interactive 3D style preview.
     - POV-Ray: Use **`povray_export`** to generate `.pov` scene files.
  4. **Animations & GIFs**:
     - Orbit turntable: Use **`rotation_giffer`** to render smooth $360^\circ$ looping GIF animations, or **`auto_rotator`** for continuous live turntable spinning in the 3D viewport.
     - Molecular Dynamics trajectories: Use **`animated_xyz_giffer`** to step through multi-frame XYZ trajectories and export animated GIFs.

---

### Use Case 5: AI-Assisted Chemistry Research & Workflow Automation
**Scenario**: You want to query reaction mechanisms, brainstorm synthesis routes, or control MoleditPy using LLMs and desktop AI assistants.

* **Recommended Toolchain**:
  1. **Interactive AI Chat**:
     - Google Gemini: **`chat_with_molecule_neo`** (automatically injects current SMILES and molecular descriptors into Google Gemini).
     - OpenAI ChatGPT: **`chat_with_molecule_neo_chatgpt`**.
     - Offline / Private Local LLM (Ollama, LM Studio): **`chat_with_molecule_neo_local`**.
  2. **Desktop Agent Integration**: Activate **`mcp_server`** to expose MoleditPy directly to Claude Desktop and AI coding assistants via the Model Context Protocol.

---

### Use Case 6: Organic Synthesis Planning, Protecting Groups & Reactions
**Scenario**: You are planning a multi-step synthesis and want to quickly import starting materials by name or paper screenshot, add protecting groups, draw reaction schemes, and predict characterization data.

* **Recommended Toolchain**:
  1. **Structure Ingestion**:
     - From name / CAS: Use **`pubchem_name_ressolver`** (online) or **`opsin_name_to_structure`** (offline systematic IUPAC names using OPSIN).
     - From paper screenshot: Use **`decimer_plugin`** (deep learning Optical Chemical Structure Recognition).
     - From ChemDraw: Use **`paste_from_chemdraw`** to paste clipboard data directly into MoleditPy.
  2. **Substituents & Functional Groups**:
     - In 2D: Open **`group_template`** to click-place common protecting groups (Boc, Ts, TBS, Fmoc, etc.) from a palette of 310+ abbreviations.
     - In 3D: Use **`functional_group_replacer_3d`** to select an atom in the 3D viewport and substitute it with an alkyl, aryl, carbonyl, or heterocyclic group while preserving neighboring coordinates.
  3. **Reaction Schemes**: Open **`reaction_sketcher`** to layout 2D reaction steps with reaction arrows, plus signs, conditions, and annotations.
  4. **Strain & Homodesmotic Reactions**: Use **`strain_homodesmotic_reaction_generator`** to classify atom bonding environments and construct a balanced homodesmotic equation for ring strain quantification.
  5. **Spectra & Adduct Prediction**:
     - NMR chemical shifts: **`nmr_predictor_nmrshiftdb2`** ($^1\text{H}$ and $^{13}\text{C}$).
     - Mass spectrometry & adducts: **`ms_spectrum_simulation_neo`** (EI-MS isotopic pattern simulator) and **`compound_info_report`** (printable synthesis sheet with $[M+H]^+$, $[M+Na]^+$, $[M-H]^-$ adducts).

---

## Part II: Complete Problem & Solution Matrix (All 78 Plugins)

### 1. Import & Format Conversion
| What I want to do | Suggested Plugin | Plugin ID | Key Features & Implementation | Requirements / Notes |
| :--- | :--- | :--- | :--- | :--- |
| Import varied chemistry formats (PDB, InChI, CML, Mol2, etc.) | **OpenBabel Conversion Tool** | `openbabel_conversion_tool` | Multi-molecule file reader and converter powered by OpenBabel. | `openbabel-wheel` |
| Paste raw XYZ coordinates directly from clipboard | **Paste XYZ** | `paste_xyz` | Clipboard XYZ parser dialog with automatic element and coordinate assignment. | Built-in |
| Paste structures directly from ChemDraw clipboard | **Paste from ChemDraw** | `paste_from_chemdraw` | Decodes ChemDraw binary clipboard data directly into editable MoleditPy molecules. | Tested on ChemDraw 25.5 |
| Convert image/screenshot of a structure to editable molecule | **DECIMER Image Importer** | `decimer_plugin` | Deep learning Optical Chemical Structure Recognition (OCSR) predicting SMILES from images. | `DECIMER`, `Pillow` |
| View crystal structures and unit cells from CIF files | **CIF Viewer** | `cif_viewer` | Crystallographic unit cell, supercell expansion, fractional coordinates, and powder pattern preview. | `pymatgen` |
| Search and import from intranet chemical structure database | **Molibrary Browser** | `molibrary` | Connects MoleditPy to a local Molibrary server for structure searching and protocol storage. | Local Molibrary server |
| Encrypt and password-protect proprietary project files | **Encrypted Project** | `encrypted_project` | AES-128 password encryption for saving and opening protected `.pmeenc` project files. | `cryptography` |
| Open and visualize volumetric Gaussian `.cube` files | **Cube File Viewer** | `cube_file_viewer` | 3D isosurface rendering with positive/negative color mapping, custom isovalues, and wireframes. | `pyvista`, `numpy` |
| Visualize Cube files with PBR materials and ambient occlusion | **Cube File Viewer Advanced** | `cube_file_viewer_advanced` | Advanced volumetric rendering with PBR surface materials, SSAO, lighting, and textures. | `pyvista`, `numpy` |
| Automatically detect and dispatch Gaussian FCHK files | **Gaussian FCHK Loader** | `gaussian_fchk_loader` | Smart loader dialog for `.fchk`, `.fch`, and `.fck` files dispatching to Frequency or MO Analyzer. | Built-in |

---

### 2. Chemical Names, Identifiers & Databases
| What I want to do | Suggested Plugin | Plugin ID | Key Features & Implementation | Requirements / Notes |
| :--- | :--- | :--- | :--- | :--- |
| Convert common/trade names or CAS numbers to structures | **PubChem Name Resolver** | `pubchem_name_ressolver` | Online query to PubChem PUG REST API; loads 2D/3D structure directly into editor. | Internet connection |
| Lookup formula, exact mass, and IUPAC name from PubChem | **PubChem Structure Identifier** | `pubchem_structure_identifier` | Generates canonical SMILES and fetches verified physical properties and IUPAC names. | Internet connection |
| Convert IUPAC names to structures completely offline | **OPSIN Name to Structure** | `opsin_name_to_structure` | Offline systematic IUPAC name-to-structure parser using OPSIN. | Java JRE, `py2opsin` |
| Generate printable synthesis data sheet with mass adducts | **Compound Info Report** | `compound_info_report` | Generates summary report with exact mass, formula, and adducts ($[M+H]^+$, $[M+Na]^+$, etc.). | Built-in |

---

### 3. 2D Drawing & Substituents
| What I want to do | Suggested Plugin | Plugin ID | Key Features & Implementation | Requirements / Notes |
| :--- | :--- | :--- | :--- | :--- |
| Place common functional and protecting groups from a palette | **Group Template** | `group_template` | Searchable palette of 310+ standard substituent group abbreviations (Boc, Ts, TBS, etc.). | Built-in |
| Draw complete 2D reaction schemes with arrows and reagents | **Reaction Sketcher** | `reaction_sketcher` | Dedicated toolbar adding reaction arrows, plus signs, conditions, and reaction block exports. | Built-in |
| Place dummy atoms (`*`) for R-groups or coordination points | **Dummy Atom Mode** | `dummy_atom_mode` | Adds a dummy atom tool (`*`) to the 2D canvas palette for generic connection points. | Built-in |
| Propagate 2D modifications without losing existing 3D shape | **Structural Updater** | `structural_updater` | Applies 2D structural edits to 3D conformation without full stochastic re-embedding. | Built-in |
| Render 3D stereochemical depth cues on the 2D sketcher | **3D Molecule on 2D** | `3d_molecule_on_2d` | Projects 3D orientation, depth cues, and wedge/dash bonds back onto the 2D canvas. | Built-in |

---

### 4. 3D Conformation & Geometry Optimization
| What I want to do | Suggested Plugin | Plugin ID | Key Features & Implementation | Requirements / Notes |
| :--- | :--- | :--- | :--- | :--- |
| Semiempirical quantum geometry optimization (GFN2-xTB) | **xTB Optimizer** | `xtb_optimizer` | GFN2-xTB / GFN1-xTB optimization via tblite/ASE on a background thread with live energy table. | `tblite`, `ase` |
| Universal force-field optimization for entire periodic table ($Z=1..118$) | **PMEFF Plugin** | `pmeff_plugin` | Self-contained universal force field with per-term energy decomposition and vibrational minimum check. | Built-in |
| Run ab initio HF or DFT optimization inside MoleditPy | **PySCF Calculator** | `pyscf_calculator` | Full in-app QM calculation suite: energy, GeomeTRIC geometry optimization, frequencies, and MOs. | `pyscf`, `geometric` |
| Resolve severe steric clashes and knotted ring systems | **Complex Molecule Untangler** | `complex_molecule_untangler` | Monte Carlo-based steric clash resolution algorithm that untangles crowded 3D structures. | Built-in |
| Search low-energy conformers of flexible molecules | **Conformational Search** | `conformational_search` | Generates multiple conformers using RDKit, minimizes them, and clusters low-energy conformers. | Built-in |
| Snap alkyl/aliphatic chains to straight all-trans zig-zags | **All-Trans Optimizer** | `all-trans_optimizer` | Geometric tool setting non-cyclic chain dihedrals (C, N, O, P, S, Si) to anti-periplanar ($180^\circ$). | Built-in |
| Watch force-field relaxation interactively step-by-step | **Step Optimizer** | `step_optimizer` | Interactive force-field relaxation showing coordinate evolution step-by-step with 3D animation. | Built-in |

---

### 5. 3D Coordinates & Editing
| What I want to do | Suggested Plugin | Plugin ID | Key Features & Implementation | Requirements / Notes |
| :--- | :--- | :--- | :--- | :--- |
| Edit Cartesian coordinates $(x, y, z)$ in a spreadsheet table | **XYZ Editor** | `xyz_editor` | Table-based editor for atom coordinates, symbols, ghost atoms, with 3D click picking and H-adjust. | Built-in |
| Modify bond lengths, orders, or create bonds by clicking in 3D | **Bond Editor** | `bond_editor` | Table-based bond editor: adjust bond lengths, change orders, kekulize, and click atoms in 3D to bind. | Built-in |
| Set per-atom formal charges and radical electrons | **Charge Editor** | `charge_editor` | Table editor with 3D click picking: set formal charge ($-4..+4$) and radical $e^-$ ($0..4$), tallies net charge & multiplicity ($2S+1$). | Built-in |
| Replace a selected atom with a functional group in 3D | **3D Functional Group Replacer** | `functional_group_replacer_3d` | Click an atom in the 3D viewport to substitute it with a functional group while preserving neighbor positions. | Built-in |
| Detect rings and position NICS(0)/NICS(1) ghost probes | **NICS Placer** | `nics_placer` | Automatically finds aromatic ring centers and inserts Bq ghost atoms at $0\,\text{\AA}$ and $\pm 1.0\,\text{\AA}$ probe positions. | Built-in |
| Cleave crystal surface slabs with custom Miller indices $(hkl)$ | **Slab Builder** | `slab_builder` | Cuts surface slabs from CIFs along Miller indices $(hkl)$ with user-defined thickness, vacuum, and termination. | `pymatgen` |

---

### 6. DFT & Quantum Chemistry Input Preparation
| What I want to do | Suggested Plugin | Plugin ID | Key Features & Implementation | Requirements / Notes |
| :--- | :--- | :--- | :--- | :--- |
| Create advanced ORCA inputs with keywords and block editor | **ORCA Input Generator Pro** | `orca_input_generator_pro` | Validated ORCA keyword builder, method/basis presets, CPCM/SMD solvation, and coordinate block editor. | Built-in |
| Rapidly convert XYZ to basic ORCA input format | **ORCA xyz2inp GUI** | `orca_xyz2inp_gui` | Lightweight template GUI for generating quick ORCA inputs. | Built-in |
| Generate Gaussian input decks (`.gjf` / `.com`) with presets | **Gaussian Input Generator Pro** | `gaussian_input_generator_pro` | Route section builder, memory/processor controls, solvent models, and multi-job step support. | Built-in |
| Generate clean PySCF Python execution scripts | **PySCF Input Generator** | `pyscf_input_generator` | Generates runnable PySCF scripts configured with methods, basis sets, and spin parameters. | Built-in |
| Prepare input files for GAMESS (US) | **GAMESS Input Generator** | `gamess_input_generator` | Generates `$CONTRL`, `$BASIS`, `$DATA`, and SCF convergence settings for GAMESS. | Built-in |
| Prepare input files for MOPAC semi-empirical methods | **MOPAC Input Generator** | `mopac_input_generator` | Generates MOPAC keyword headers (PM6, PM7, RM1) with coordinates and charge/mult flags. | Built-in |
| Prepare input files for Psi4 | **Psi4 Input Generator** | `psi4_input_generator` | Generates Python-based or standard text input decks for Psi4 quantum chemistry calculations. | Built-in |
| Prepare input files for NWChem | **NWChem Input Generator** | `nwchem_input_generator` | Generates structured NWChem input files with memory allocations, theory, and basis sets. | Built-in |
| Generate VASP inputs (POSCAR, INCAR, KPOINTS) | **VASP Input Generator** | `vasp_input_generator` | Generates periodic VASP input sets from molecules in vacuum boxes or CIF crystal structures. | `numpy`, `rdkit` |
| Generate Quantum ESPRESSO pw.x input files | **Quantum ESPRESSO Input Generator** | `qe_input_generator` | Generates `pw.x` input files with vacuum padding, k-point sampling, and pseudopotential templates. | `numpy`, `rdkit` |
| Generate CP2K Quickstep input files | **CP2K Input Generator** | `cp2k_input_generator` | Prepares CP2K Quickstep inputs with cell parameters, GTH/MOLOPT pseudopotentials, and OT solver. | `numpy`, `rdkit` |
| Calculate ring strain energy via homodesmotic reactions | **Strain Homodesmotic Reaction Generator** | `strain_homodesmotic_reaction_generator` | Classifies atom bonding environments and builds balanced homodesmotic reaction equations. | `scipy`, `numpy` |

---

### 7. Calculation Analysis & Output Visualization
| What I want to do | Suggested Plugin | Plugin ID | Key Features & Implementation | Requirements / Notes |
| :--- | :--- | :--- | :--- | :--- |
| Analyze Gaussian vibrational frequencies and export IR GIFs | **Gaussian Freq Analyzer** | `gaussian_freq_analyzer` | Parses Gaussian FCHK files, plots interactive IR spectra, animates vibrational modes, and exports GIFs. | `Pillow`, `numpy` |
| Analyze ORCA vibrational frequencies and plot IR spectrum | **ORCA Freq Analyzer** | `orca_freq_analyzer` | Reads ORCA `.out` files to display harmonic vibrational frequencies, normal mode vectors, and IR spectra. | `Pillow`, `numpy` |
| Render Gaussian molecular orbitals (HOMO/LUMO) from FCHK | **Gaussian MO Analyzer** | `gaussian_mo_analyzer` | Evaluates basis function coefficients and computes 3D Cube isosurfaces for arbitrary MOs (S, P, D, F, G shells). | `pyvista`, `numpy` |
| Parse ORCA outputs (SCF, orbital levels, TD-DFT UV-Vis) | **ORCA Result Analyzer** | `orca_result_analyzer` | Comprehensive ORCA post-processor: SCF energy trace, orbital diagrams, TD-DFT UV-Vis, and NMR shielding. | `matplotlib` |
| Plot 2D NICS shielding contours & 3D ICSS isosurfaces | **ORCA NICS Analyzer** | `orca_nics_analyzer` | Analyzes NICS shielding tensors from ORCA outputs: 1D scan profiles, 2D contour maps, and 3D ICSS cubes. | `pyvista`, `matplotlib` |
| Map ESP onto electron density isosurface from two Cube files | **Mapped Cube Viewer** | `mapped_cube_viewer` | Maps property values (e.g. ESP) onto geometric isosurfaces (e.g. electron density) using two `.cube` files. | `pyvista`, `numpy` |
| Compare up to 4 Cube files simultaneously in 3D | **Orbital Comparator** | `orbital_comparator` | Loads up to 4 Cube files side-by-side or overlaid with independent color maps, isovalues, and opacities. | `pyvista`, `numpy` |
| Predict $^1\text{H}$ and $^{13}\text{C}$ NMR chemical shifts | **NMR Predictor (nmrshiftdb2)** | `nmr_predictor_nmrshiftdb2` | Queries nmrshiftdb2 engine to predict $^1\text{H}$ and $^{13}\text{C}$ chemical shifts and displays spectra. | Java JRE |
| Simulate mass spectrometry (EI-MS) fragmentation pattern | **MS Spectrum Simulation Neo** | `ms_spectrum_simulation_neo` | Simulates electron ionization mass spectrum with Gaussian peak broadening and isotopic abundances. | Built-in |
| Detect Schoenflies point group symmetry and symmetrize 3D | **Symmetry Analyzer** | `symmetry_analyzer` | Detects point group symmetry ($C_{2v}$, $D_{3h}$, $O_h$, etc.) and refines/symmetrizes coordinates. | `pymatgen` |
| Align multiple conformations and calculate RMSD | **Molecule Comparator** | `molecule_comparator` | Aligns multiple structures in 3D space, calculates RMSD, and renders visual overlay with custom colors. | Built-in |

---

### 8. HPC & Cluster Job Management
| What I want to do | Suggested Plugin | Plugin ID | Key Features & Implementation | Requirements / Notes |
| :--- | :--- | :--- | :--- | :--- |
| Submit jobs to remote clusters via SSH and monitor queues | **Job Manager** | `job_manager` | Remote SSH client supporting SLURM, PBS, SGE, LSF, and local execution. Preconfigured command lines for ORCA, Gaussian, CP2K, GAMESS, MOPAC, NWChem, Psi4, PySCF, QE, VASP, and xTB. Supports job dependency chaining and timed hold. | Built-in |

---

### 9. Rendering, Styling & Ray-Tracing (Blender / POV-Ray)
| What I want to do | Suggested Plugin | Plugin ID | Key Features & Implementation | Requirements / Notes |
| :--- | :--- | :--- | :--- | :--- |
| Configure PBR lighting, depth peeling, SSAO, and outlines | **Advanced Rendering** | `advanced_rendering` | Fine-grained rendering controls: PBR materials, depth peeling for translucent surfaces, eye-dome lighting, and outlines. | `pyvista` |
| Switch MoleditPy to a sleek dark mode theme | **Dark Mode Theme** | `dark_mode_theme` | Applies a unified modern dark stylesheet across the 2D sketcher, 3D viewport, and plugin dialogs. | Built-in |
| Color specific atoms with custom RGB colors | **Atom Colorizer** | `atom_colorizer` | Select individual atoms in the 3D viewport and assign custom colors for presentations and figures. | Built-in |
| Color and style specific bonds | **Bond Colorizer** | `bond_colorizer` | Select bonds by index or atom pair and style their color. | Built-in |
| Overlay Van der Waals contact surface on 3D molecule | **VDW Radii Overlay** | `vdw_radii_overlay` | Computes and displays merged Van der Waals atomic spheres as an interactive translucent overlay. | `pyvista` |
| Draw 3D dipole or property vector arrows | **Vector Viewer** | `vector_viewer` | Renders 3D directional vector arrows with customizable magnitude, origin, and color. | `pyvista` |
| Align camera to exact axis views or bookmark viewpoints | **Camera Position Setter** | `camera_position_setter` | Snaps camera to standard axes ($+X, -X, +Y, -Y, +Z, -Z$), sets exact azimuth/elevation, and saves viewpoints. | `pyvista` |
| Continuous turntable rotation of 3D molecule | **Auto Rotator** | `auto_rotator` | Continuously orbits the camera around a selected Cartesian axis for exhibition and demonstration displays. | `pyvista` |
| Capture ultra-high-resolution (4K/8K) transparent PNGs | **High Resolution Imager** | `high_res_imager` | Offscreen rendering capture supporting 2K, 4K, 8K resolutions and transparent background exports. | `pyvista` |
| Create animated GIFs from multi-frame MD trajectory XYZs | **Animated XYZ Giffer** | `animated_xyz_giffer` | Trajectory player with scrubbing slider, play/pause controls, and GIF recorder. | `Pillow` |
| Render smooth $360^\circ$ rotating GIF animations | **Rotation Giffer** | `rotation_giffer` | Automatically orbits the camera $360^\circ$ around global/view axes to export seamless looping GIFs. | `Pillow` |
| Export Python script to build molecular mesh in Blender | **Blender Export** | `blender_export` | Generates a clean Python script (`bpy`) that reconstructs atoms, bonds, and materials in Blender. | Built-in |
| Export stylized 3D models (cartoon, glass, low-poly) | **Blender Export Pro** | `blender_export_pro` | Advanced stylized Blender export with real-time 3D style preview (cartoon, glass, clay, low-poly). | Built-in |
| Export scene for POV-Ray photorealistic ray-tracing | **POV-Ray Export** | `povray_export` | Generates `.pov` scene files with realistic lighting, shadows, and camera parameters for POV-Ray. | Built-in |

---

### 10. AI Assistants & Model Context Protocol (MCP)
| What I want to do | Suggested Plugin | Plugin ID | Key Features & Implementation | Requirements / Notes |
| :--- | :--- | :--- | :--- | :--- |
| Chat about the molecule with Google Gemini (auto-context) | **Chat with Molecule Neo (Gemini)** | `chat_with_molecule_neo` | Interactive chat assistant automatically injecting SMILES and molecular descriptors into Google Gemini. | `google-genai` |
| Chat about the molecule with OpenAI ChatGPT | **Chat with Molecule Neo (ChatGPT)** | `chat_with_molecule_neo_chatgpt` | Interactive chat assistant powered by OpenAI API with molecular context injection. | `openai` |
| Chat with an offline, private local LLM (Ollama, LM Studio) | **Chat with Molecule Neo (Local)** | `chat_with_molecule_neo_local` | Connects to local OpenAI-compatible API servers for completely private, offline chemistry queries. | `openai` |
| Connect MoleditPy to Claude Desktop or AI coding agents | **MCP Server** | `mcp_server` | Runs an embedded Model Context Protocol (MCP) server enabling AI assistants to inspect and edit structures. | Built-in |

---

### 11. Application Utilities, Scripting & Presets
| What I want to do | Suggested Plugin | Plugin ID | Key Features & Implementation | Requirements / Notes |
| :--- | :--- | :--- | :--- | :--- |
| Install, update, and search plugins from official repository | **Plugin Installer** | `plugin_installer` | Graphical plugin store connected to the official online registry for single-click installation and updates. | Built-in |
| Save and load customized settings presets | **Settings Saver** | `settings_saver` | Export, import, and manage setting presets (atom colors, rendering styles, layout) across sessions. | Built-in |
| Save timestamps, author, and audit metadata in project file | **Metadata Saver** | `metadata_saver` | Hooks into project saves to store timestamp, username, OS, and file path for debugging and record-keeping. | Built-in |
| Open interactive Python REPL to inspect and script MoleditPy | **Python Console** | `console` | In-app Python interpreter with live runtime access to `mw` (MainWindow) and `mol` (current molecule). | Built-in |

---

## Installing and Managing Plugins

- **Using Plugin Manager**: Go to **Plugins** $\rightarrow$ **Plugin Manager** in MoleditPy to enable/disable plugins, view details, or search installed plugins with the search bar.
- **Using Plugin Installer**: Use **Plugin Installer** (`plugin_installer`) to browse the official repository and install any missing plugin with a single click.
- For complete details, see [Using Plugins](./Using-Plugins).
