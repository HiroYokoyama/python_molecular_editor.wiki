# What You Can Do with Plugins: Typical Use Cases & Solutions

MoleditPy features an official registry of **78 plugins** spanning quantum chemistry input creation, post-SCF analysis, AI molecular assistants, periodic surface modeling, and publication-grade rendering.

This guide is organized into two parts:
- **Part I: Typical Use Cases & Recommended Workflows** — End-to-end combinations of plugins for common computational and synthetic chemistry tasks.
- **Part II: Complete Problem & Solution Matrix** — A comprehensive breakdown of **all 78 plugins** mapping every specific user goal to its corresponding plugin.

---

## Part I: Typical Use Cases & Recommended Workflows

### Use Case 1: Preparing and Running DFT Calculations (ORCA / Gaussian / PySCF)
**Scenario**: You sketched a target complex or organic molecule in 2D/3D and need to optimize the geometry, compute IR/Raman frequencies, inspect molecular orbitals, and visualize NICS aromaticity.

* **Recommended Toolchain**:
  1. **Structure Optimization**: Use **`xtb_optimizer`** (GFN2-xTB) or **`pmeff_plugin`** for rapid pre-optimization before expensive DFT.
  2. **Charge & Spin Check**: Open **`charge_editor`** to confirm net molecular charge and spin multiplicity.
  3. **Input Generation**:
     - For ORCA: Use **`orca_input_generator_pro`** (supports keyword presets, solvent models like CPCM/SMD, and dispersion corrections). If calculating aromaticity, run **`nics_placer`** first to insert Bq ghost probes.
     - For Gaussian: Use **`gaussian_input_generator_pro`**.
     - For PySCF: Use **`pyscf_calculator`** to run calculations directly inside MoleditPy without leaving the application.
  4. **Job Submission**: Dispatch inputs to your remote HPC cluster using **`job_manager`** over SSH.
  5. **Result Analysis**:
     - Vibrational modes: **`orca_freq_analyzer`** or **`gaussian_freq_analyzer`** (includes animated normal modes and IR spectra).
     - Molecular Orbitals / ESP: **`gaussian_mo_analyzer`** or **`orca_result_analyzer`**.
     - Aromaticity: **`orca_nics_analyzer`** for 2D shielding contour maps and 3D ICSS isosurfaces.

---

### Use Case 2: Surface Chemistry, Slabs & Periodic DFT (VASP / Quantum ESPRESSO / CP2K)
**Scenario**: You have a crystallographic CIF file of a bulk catalyst or crystal and want to cleave a surface slab, add a vacuum layer, adsorb a molecule, and generate periodic DFT inputs.

* **Recommended Toolchain**:
  1. **Crystal Visualization**: Open the `.cif` file using **`cif_viewer`** to inspect unit cell and supercell geometry.
  2. **Surface Slab Cleaving**: Use **`slab_builder`** to cut a slab along Miller indices $(hkl)$, choose atomic termination, layer thickness, and vacuum padding.
  3. **Periodic Input Preparation**:
     - For VASP: **`vasp_input_generator`** (POSCAR, INCAR, KPOINTS, recommended PAW potentials).
     - For Quantum ESPRESSO: **`qe_input_generator`** (`pw.x` input with k-point grids).
     - For CP2K: **`cp2k_input_generator`** (Quickstep inputs with GTH/MOLOPT pseudopotentials).
  4. **Cluster Execution**: Submit the calculation queue with **`job_manager`**.

---

### Use Case 3: Conformational Search & Flexible Polymer/Alkyl Chain Modeling
**Scenario**: Your molecule contains long aliphatic chains or multiple rotatable bonds that tangled into an unnatural steric clash or high-energy folded conformation.

* **Recommended Toolchain**:
  1. **Steric Clash Resolution**: Run **`complex_molecule_untangler`** (Monte Carlo clash resolution) to untangle overlapping rings and branches.
  2. **Alkyl Chain Straightening**: Apply **`all-trans_optimizer`** to instantly snap aliphatic chains into ideal anti-periplanar ($180^\circ$) zig-zag conformations.
  3. **Conformer Exploration**: Run **`conformational_search`** to sample low-energy rotamers.
  4. **Fine Geometrical Tuning**: Use **`bond_editor`** or **`xyz_editor`** to set exact bond distances and angles in 3D.

---

### Use Case 4: Creating Journal Figures, Cover Art & 3D Animations
**Scenario**: You need to produce publication-ready high-resolution ray-traced renderings, stylized artistic figures, or trajectory animations for supplementary info or slides.

* **Recommended Toolchain**:
  1. **In-App High-DPI Capture**: Use **`advanced_rendering`** (SSAO, depth peeling, PBR materials) combined with **`high_res_imager`** to capture 4K/8K images with transparent backgrounds.
  2. **Camera Bookmarking**: Use **`camera_position_setter`** to align exactly to Cartesian axes or save reproducible viewpoints.
  3. **Ray-Tracing via Blender**:
     - Standard rendering: **`blender_export`** (generates pure `bpy` scripts).
     - Artistic / Cover Art: **`blender_export_pro`** (cartoon, glass, clay, and low-poly styles).
     - POV-Ray: **`povray_export`** for classic scientific ray-tracing.
  4. **Animations & GIFs**:
     - Orbit turntable: **`rotation_giffer`** or **`auto_rotator`**.
     - Molecular Dynamics trajectories: **`animated_xyz_giffer`**.

---

### Use Case 5: AI-Assisted Chemistry Research & Workflow Automation
**Scenario**: You want to query reaction mechanisms, predict synthesis routes, or control MoleditPy using LLMs and desktop AI assistants.

* **Recommended Toolchain**:
  1. **Interactive AI Chat**:
     - Google Gemini: **`chat_with_molecule_neo`** (auto-injects current SMILES and properties).
     - OpenAI ChatGPT: **`chat_with_molecule_neo_chatgpt`**.
     - Offline / Private Local LLM (Ollama, LM Studio): **`chat_with_molecule_neo_local`**.
  2. **Desktop Agent Integration**: Activate **`mcp_server`** to expose MoleditPy directly to Claude Desktop and agentic tools via the Model Context Protocol.

---

### Use Case 6: Organic Synthesis Planning & Structure Lookup
**Scenario**: You are planning a multi-step synthesis and want to quickly import starting materials by name, add protecting groups, draw reaction schemes, and predict spectra.

* **Recommended Toolchain**:
  1. **Structure Ingestion**:
     - From name / CAS: **`pubchem_name_ressolver`** (online) or **`opsin_name_to_structure`** (offline systematic IUPAC).
     - From paper screenshot: **`decimer_plugin`** (AI image-to-structure).
     - From ChemDraw: **`paste_from_chemdraw`**.
  2. **Substituent Placement**: Open **`group_template`** to click-place common protecting groups (Boc, Ts, TBS, Fmoc, etc.) from a palette of 310+ abbreviations.
  3. **Reaction Schemes**: Use **`reaction_sketcher`** to layout 2D reaction steps with arrows, reagents, and conditions.
  4. **Characterization Checks**:
     - NMR chemical shifts: **`nmr_predictor_nmrshiftdb2`** ($^1\text{H}$ and $^{13}\text{C}$).
     - Mass spectrometry & adducts: **`ms_spectrum_simulation_neo`** and **`compound_info_report`**.

---

## Part II: Complete Problem & Solution Matrix (All 78 Plugins)

### 1. Import & Format Conversion
| What I want to do | Suggested Plugin | Plugin ID | Requirements / Notes |
| :--- | :--- | :--- | :--- |
| Import varied chemistry formats (PDB, InChI, CML, etc.) | **OpenBabel Conversion Tool** | `openbabel_conversion_tool` | `openbabel-wheel` |
| Paste raw XYZ coordinates directly from clipboard | **Paste XYZ** | `paste_xyz` | Built-in |
| Paste structures directly from ChemDraw clipboard | **Paste from ChemDraw** | `paste_from_chemdraw` | Tested on ChemDraw 25.5 |
| Convert image/screenshot of a structure to editable molecule | **DECIMER Image Importer** | `decimer_plugin` | `DECIMER`, `Pillow` |
| View crystal structures and unit cells from CIF files | **CIF Viewer** | `cif_viewer` | `pymatgen` |
| Search and import from intranet chemical structure database | **Molibrary Browser** | `molibrary` | Local Molibrary server |
| Encrypt and password-protect proprietary project files | **Encrypted Project** | `encrypted_project` | `cryptography` |
| Open and visualize volumetric Gaussian `.cube` files | **Cube File Viewer** | `cube_file_viewer` | `pyvista`, `numpy` |
| Visualize Cube files with PBR materials and ambient occlusion | **Cube File Viewer Advanced** | `cube_file_viewer_advanced` | `pyvista`, `numpy` |
| Automatically detect and dispatch Gaussian FCHK files | **Gaussian FCHK Loader** | `gaussian_fchk_loader` | Dispatches to Freq or MO |

---

### 2. Chemical Names, Identifiers & Databases
| What I want to do | Suggested Plugin | Plugin ID | Requirements / Notes |
| :--- | :--- | :--- | :--- |
| Convert common/trade names or CAS numbers to structures | **PubChem Name Resolver** | `pubchem_name_ressolver` | PubChem PUG REST API |
| Lookup formula, exact mass, and IUPAC name from PubChem | **PubChem Structure Identifier** | `pubchem_structure_identifier` | Online PubChem query |
| Convert IUPAC names to structures completely offline | **OPSIN Name to Structure** | `opsin_name_to_structure` | Java JRE, `py2opsin` |
| Generate printable synthesis data sheet with mass adducts | **Compound Info Report** | `compound_info_report` | Computes $[M+H]^+$, $[M+Na]^+$, etc. |

---

### 3. 2D Drawing & Substituents
| What I want to do | Suggested Plugin | Plugin ID | Requirements / Notes |
| :--- | :--- | :--- | :--- |
| Place common functional and protecting groups from a palette | **Group Template** | `group_template` | 310+ standard abbreviations |
| Draw complete 2D reaction schemes with arrows and reagents | **Reaction Sketcher** | `reaction_sketcher` | Dedicated reaction toolbar |
| Place dummy atoms (`*`) for R-groups or coordination points | **Dummy Atom Mode** | `dummy_atom_mode` | Adds `*` tool to 2D canvas |
| Propagate 2D modifications without losing existing 3D shape | **Structural Updater** | `structural_updater` | Smart partial coordinate update |
| Render 3D stereochemical depth cues on the 2D sketcher | **3D Molecule on 2D** | `3d_molecule_on_2d` | Depth-aware 2D projection |

---

### 4. 3D Conformation & Geometry Optimization
| What I want to do | Suggested Plugin | Plugin ID | Requirements / Notes |
| :--- | :--- | :--- | :--- |
| Semiempirical quantum geometry optimization (GFN2-xTB) | **xTB Optimizer** | `xtb_optimizer` | `tblite`, `ase` |
| Universal force-field optimization for entire periodic table ($Z=1..118$) | **PMEFF Plugin** | `pmeff_plugin` | Universal force field |
| Run ab initio HF or DFT optimization inside MoleditPy | **PySCF Calculator** | `pyscf_calculator` | `pyscf`, `geometric` |
| Resolve severe steric clashes and knotted ring systems | **Complex Molecule Untangler** | `complex_molecule_untangler` | Monte Carlo untangling |
| Search low-energy conformers of flexible molecules | **Conformational Search** | `conformational_search` | Conformer generation & filtering |
| Snap alkyl/aliphatic chains to straight all-trans zig-zags | **All-Trans Optimizer** | `all-trans_optimizer` | Dihedral alignment |
| Watch force-field relaxation interactively step-by-step | **Step Optimizer** | `step_optimizer` | Real-time 3D animation |

---

### 5. 3D Coordinates & Editing
| What I want to do | Suggested Plugin | Plugin ID | Requirements / Notes |
| :--- | :--- | :--- | :--- |
| Edit Cartesian coordinates $(x, y, z)$ in a spreadsheet table | **XYZ Editor** | `xyz_editor` | Supports ghost atoms |
| Modify bond lengths, orders, or create bonds by clicking in 3D | **Bond Editor** | `bond_editor` | Interactive 3D manipulation |
| Inspect and assign formal charges and radical electrons | **Charge Editor** | `charge_editor` | Total charge and spin tally |
| Replace a selected atom with a functional group in 3D | **3D Functional Group Replacer** | `functional_group_replacer_3d` | Preserves neighbor geometry |
| Detect rings and position NICS(0)/NICS(1) ghost probes | **NICS Placer** | `nics_placer` | Bq ghost atom insertion |
| Cleave crystal surface slabs with custom Miller indices $(hkl)$ | **Slab Builder** | `slab_builder` | Surface slab & vacuum builder |

---

### 6. DFT & Quantum Chemistry Input Preparation
| What I want to do | Suggested Plugin | Plugin ID | Requirements / Notes |
| :--- | :--- | :--- | :--- |
| Create advanced ORCA inputs with keywords and block editor | **ORCA Input Generator Pro** | `orca_input_generator_pro` | Validated ORCA syntax |
| Rapidly convert XYZ to basic ORCA input format | **ORCA xyz2inp GUI** | `orca_xyz2inp_gui` | Lightweight template |
| Generate Gaussian input decks (`.gjf` / `.com`) with presets | **Gaussian Input Generator Pro** | `gaussian_input_generator_pro` | Route section syntax checks |
| Generate clean PySCF Python execution scripts | **PySCF Input Generator** | `pyscf_input_generator` | Script generator |
| Prepare input files for GAMESS (US) | **GAMESS Input Generator** | `gamess_input_generator` | `$CONTRL`, `$BASIS`, etc. |
| Prepare input files for MOPAC semi-empirical methods | **MOPAC Input Generator** | `mopac_input_generator` | PM6, PM7, RM1 support |
| Prepare input files for Psi4 | **Psi4 Input Generator** | `psi4_input_generator` | Python or standard format |
| Prepare input files for NWChem | **NWChem Input Generator** | `nwchem_input_generator` | Structured directives |
| Generate VASP inputs (POSCAR, INCAR, KPOINTS) | **VASP Input Generator** | `vasp_input_generator` | Molecule box or crystal |
| Generate Quantum ESPRESSO pw.x input files | **Quantum ESPRESSO Input Generator** | `qe_input_generator` | Supercells & k-points |
| Generate CP2K Quickstep input files | **CP2K Input Generator** | `cp2k_input_generator` | GTH/MOLOPT pseudopotentials |
| Calculate ring strain energy via homodesmotic reactions | **Strain Homodesmotic Reaction Generator** | `strain_homodesmotic_reaction_generator` | Reaction stoichiometric balance |

---

### 7. Calculation Analysis & Output Visualization
| What I want to do | Suggested Plugin | Plugin ID | Requirements / Notes |
| :--- | :--- | :--- | :--- |
| Analyze Gaussian vibrational frequencies and export IR GIFs | **Gaussian Freq Analyzer** | `gaussian_freq_analyzer` | FCHK parser & mode animation |
| Analyze ORCA vibrational frequencies and plot IR spectrum | **ORCA Freq Analyzer** | `orca_freq_analyzer` | ORCA output parser |
| Render Gaussian molecular orbitals (HOMO/LUMO) from FCHK | **Gaussian MO Analyzer** | `gaussian_mo_analyzer` | S, P, D, F, G shells supported |
| Parse ORCA outputs (SCF, orbital levels, TD-DFT UV-Vis) | **ORCA Result Analyzer** | `orca_result_analyzer` | Comprehensive post-processor |
| Plot 2D NICS shielding contours & 3D ICSS isosurfaces | **ORCA NICS Analyzer** | `orca_nics_analyzer` | Aromaticity evaluation |
| Map ESP onto electron density isosurface from two Cube files | **Mapped Cube Viewer** | `mapped_cube_viewer` | Dual-cube property mapping |
| Compare up to 4 Cube files simultaneously in 3D | **Orbital Comparator** | `orbital_comparator` | Side-by-side or overlay |
| Predict $^1\text{H}$ and $^{13}\text{C}$ NMR chemical shifts | **NMR Predictor (nmrshiftdb2)** | `nmr_predictor_nmrshiftdb2` | Java JRE |
| Simulate mass spectrometry (EI-MS) fragmentation pattern | **MS Spectrum Simulation Neo** | `ms_spectrum_simulation_neo` | Isotope & peak broadening |
| Detect Schoenflies point group symmetry and symmetrize 3D | **Symmetry Analyzer** | `symmetry_analyzer` | `pymatgen` |
| Align multiple conformations and calculate RMSD | **Molecule Comparator** | `molecule_comparator` | Multi-structure overlay |

---

### 8. HPC & Cluster Job Management
| What I want to do | Suggested Plugin | Plugin ID | Requirements / Notes |
| :--- | :--- | :--- | :--- |
| Submit jobs to remote clusters via SSH and monitor queues | **Job Manager** | `job_manager` | SLURM, PBS, SGE, LSF, Local |

---

### 9. Rendering, Styling & Ray-Tracing (Blender / POV-Ray)
| What I want to do | Suggested Plugin | Plugin ID | Requirements / Notes |
| :--- | :--- | :--- | :--- |
| Configure PBR lighting, depth peeling, SSAO, and outlines | **Advanced Rendering** | `advanced_rendering` | `pyvista` |
| Switch MoleditPy to a sleek dark mode theme | **Dark Mode Theme** | `dark_mode_theme` | In-app theme switcher |
| Color specific atoms with custom RGB colors | **Atom Colorizer** | `atom_colorizer` | Presentation styling |
| Color and style specific bonds | **Bond Colorizer** | `bond_colorizer` | Custom bond highlights |
| Overlay Van der Waals contact surface on 3D molecule | **VDW Radii Overlay** | `vdw_radii_overlay` | Translucent VDW spheres |
| Draw 3D dipole or property vector arrows | **Vector Viewer** | `vector_viewer` | Directional arrows |
| Align camera to exact axis views or bookmark viewpoints | **Camera Position Setter** | `camera_position_setter` | Reproducible camera angles |
| Continuous turntable rotation of 3D molecule | **Auto Rotator** | `auto_rotator` | Turntable display mode |
| Capture ultra-high-resolution (4K/8K) transparent PNGs | **High Resolution Imager** | `high_res_imager` | Publication figure exporter |
| Create animated GIFs from multi-frame MD trajectory XYZs | **Animated XYZ Giffer** | `animated_xyz_giffer` | `Pillow` |
| Render smooth $360^\circ$ rotating GIF animations | **Rotation Giffer** | `rotation_giffer` | `Pillow` |
| Export Python script to build molecular mesh in Blender | **Blender Export** | `blender_export` | Generates `bpy` script |
| Export stylized 3D models (cartoon, glass, low-poly) | **Blender Export Pro** | `blender_export_pro` | Interactive style presets |
| Export scene for POV-Ray photorealistic ray-tracing | **POV-Ray Export** | `povray_export` | `.pov` scene file generator |

---

### 10. AI Assistants & Model Context Protocol (MCP)
| What I want to do | Suggested Plugin | Plugin ID | Requirements / Notes |
| :--- | :--- | :--- | :--- |
| Chat about the molecule with Google Gemini (auto-context) | **Chat with Molecule Neo (Gemini)** | `chat_with_molecule_neo` | `google-genai` |
| Chat about the molecule with OpenAI ChatGPT | **Chat with Molecule Neo (ChatGPT)** | `chat_with_molecule_neo_chatgpt` | `openai` |
| Chat with an offline, private local LLM (Ollama, LM Studio) | **Chat with Molecule Neo (Local)** | `chat_with_molecule_neo_local` | `openai` compatible endpoint |
| Connect MoleditPy to Claude Desktop or AI coding agents | **MCP Server** | `mcp_server` | Model Context Protocol |

---

### 11. Application Utilities, Scripting & Presets
| What I want to do | Suggested Plugin | Plugin ID | Requirements / Notes |
| :--- | :--- | :--- | :--- |
| Install, update, and search plugins from official repository | **Plugin Installer** | `plugin_installer` | Built-in plugin store |
| Save and load customized settings presets | **Settings Saver** | `settings_saver` | Presets management |
| Save timestamps, author, and audit metadata in project file | **Metadata Saver** | `metadata_saver` | Debugging & provenance |
| Open interactive Python REPL to inspect and script MoleditPy | **Python Console** | `console` | Access to `mw` and `mol` |

---

## Installing and Managing Plugins

- **Using Plugin Manager**: Go to **Plugins** $\rightarrow$ **Plugin Manager** in MoleditPy to enable/disable or filter installed plugins using the search bar.
- **Using Plugin Installer**: Use **Plugin Installer** (`plugin_installer`) to browse the official repository and install any missing plugin with a single click.
- For complete details, see [Using Plugins](./Using-Plugins).
