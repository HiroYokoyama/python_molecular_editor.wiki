# Troubleshooting Launch Issues on Raspberry Pi

[Home](./Home) · [Quick start](./Quick-Start) · [Illustrated tutorial](./Your-First-Molecule) · [日本語](./Troubleshooting-Launch-Issues-on-Raspberry-Pi-JP)

This guide addresses issues where `moleditpy` crashes immediately upon launch or fails to display the window when running on Raspberry Pi (Raspberry Pi OS). It assumes you installed via **[Installation for Linux](./Installation-for-Linux)** (the `moleditpy` package). The app does not detect the Raspberry Pi GPU/driver, so apply the workaround below yourself.


## On this page

- [Symptoms](#symptoms)
- [Cause](#cause)
- [Solution](#solution)
- [See also](#see-also)

## Symptoms

When launching the application, it crashes with the following error logs in the terminal:

1.  **X Window System Error:**
    ```text
    X Error of failed request: BadWindow (invalid Window parameter)
    Major opcode of failed request: 12 (X_ConfigureWindow)
    ```
2.  **OpenGL / Shader Compilation Error:**
    ```text
    vtkShaderProgram ... error: syntax error, unexpected NEW_IDENTIFIER
    attempt to add attribute without a program for attribute ndCoordIn
    Couldn't build the shader program for resolving msaa.
    ```

## Cause

The issue stems from compatibility conflicts between the Raspberry Pi graphics driver (VC4/V3D) and the visualization libraries (VTK/Qt).

1.  **OpenGL Version Mismatch:** The application requests Anti-Aliasing (MSAA) features requiring `sampler2DMS` (GLSL 1.50+). The default Raspberry Pi driver may not expose this version, causing shader compilation to fail.
2.  **Window System (Wayland vs. X11):** On Raspberry Pi OS (Bookworm and later), which uses Wayland by default, Qt may encounter race conditions when interacting with XWayland, leading to the `BadWindow` error.

## Solution

Compare ordinary startup with `moleditpy --safe`. If both fail with the same shader error, investigate the graphics environment before plugins. `QT_QPA_PLATFORM=xcb` and the Mesa overrides address different problems; confirm what is needed before saving them in a launcher.

For one attempt, prefix the command: `QT_QPA_PLATFORM=xcb MESA_GL_VERSION_OVERRIDE=3.2 MESA_GLSL_VERSION_OVERRIDE=150 moleditpy --safe`. This changes reported versions; it does not add driver capabilities. To return to the default, launch without those variables in a fresh terminal. The `export` examples below persist in the current shell until cleared or that shell closes.

You can resolve these issues by setting specific environment variables before launching the application.

### Method 1: temporary (command line)

Run the following commands in your terminal to set the variables and launch the app:

```bash
export QT_QPA_PLATFORM=xcb
export MESA_GL_VERSION_OVERRIDE=3.2
export MESA_GLSL_VERSION_OVERRIDE=150
moleditpy
```

  * `QT_QPA_PLATFORM=xcb`: Forces Qt to use the X11 backend instead of Wayland.
  * `MESA_GL_...`: Overrides the reported OpenGL version to 3.2 (GLSL 1.50), allowing the driver to attempt compiling the required shaders.

### Method 2: startup script (recommended)

To avoid typing these commands every time, create a shell script (e.g., `run_moleditpy.sh`).

1.  Create the file:
    ```bash
    nano run_moleditpy.sh
    ```
2.  Paste the following content:
    ```bash
    #!/bin/bash
    export QT_QPA_PLATFORM=xcb
    export MESA_GL_VERSION_OVERRIDE=3.2
    export MESA_GLSL_VERSION_OVERRIDE=150
    moleditpy
    ```
3.  Make it executable and run:
    ```bash
    chmod +x run_moleditpy.sh
    ./run_moleditpy.sh
    ```

-----

## See also

- [Installation for Linux](./Installation-for-Linux)
- [Troubleshooting Common Issues](./Troubleshooting-Common-Issues) — OpenGL/VTK and Qt-platform-plugin issues on other platforms
