# **Installation Guide for Windows**

This document provides instructions for installing the GUI software moleditpy in a stable execution environment using the package manager Conda.

This procedure is designed to ensure library compatibility, which can often be an issue with GUI applications, by replicating the development environment and required library versions as closely as possible.

### **Prerequisites**

* Anaconda or Miniconda must be installed on your PC.


## **Step 1: Create and Activate a New Conda Environment**

First, create a clean virtual environment dedicated to moleditpy.

1. Open the Conda Prompt  
   Find and launch "Anaconda Prompt" or "Miniconda Prompt" from the Windows Start Menu.  
2. Create a New Environment  
   Create an environment named moleditpy-env specifying a compatible Python version (e.g., 3.12).  
   ```powershell
   conda create -n moleditpy-env python=3.12
   ```

   * If prompted with Proceed (\[y\]/n)?, type y and press Enter.  
3. Activate the Created Environment  
   All subsequent operations will be performed within this new environment.  
   ```powershell
   conda activate moleditpy-env
   ```
   Confirm that the command prompt line now starts with (moleditpy-env).

## **Step 2: Install moleditpy**

With all the necessary dependencies in place, install moleditpy itself using pip.

1. Install moleditpy with pip  
   Run the following command in the activated conda environment.  
   ```powershell
   pip install moleditpy
   ```
   If you want to install specific versions that are confirmed to be compatible, run this command:  
   ```powershell
   pip install numpy==2.3.3 openbabel-wheel==3.1.1.22 PyQt6==6.9.1 QtPy==2.4.3 rdkit==2025.3.6 vtk==9.5.2 pyvista==0.46.3 pyvistaqt==0.11.3 moleditpy==1.9.4
   ```

## **Step 3: Launch moleditpy**

Once the installation is complete, launch moleditpy as a GUI application. The initial launch may take some time.

1. Run the Launch Command  
   In the command prompt (with moleditpy-env activated), execute the following:  
   ```powershell
   moleditpy
   ```
   If the moleditpy GUI window appears, the environment setup is successful.