# Security and plugin trust

The latest stable MoleditPy 5 release receives security fixes. Historical version tags support reproducibility and are not maintained. See [SECURITY.md](https://github.com/HiroYokoyama/python_molecular_editor/blob/main/SECURITY.md) for private reporting and scope.

Plugins execute Python with the same user permissions as MoleditPy and are not sandboxed. They can access files, launch programs and communicate over the network. Review the publisher and source before installing them.

Plugin Installer SHA-256 verification confirms that the downloaded file is unchanged from the reviewed version recorded in the official registry. A mismatch blocks installation, keeping the installed file tied to the version that was reviewed. Optional MCP/HTTP/SSH integrations also have their own binding, access-control and credential-handling surfaces; report issues to their owning plugin repository.

Do not publish vulnerability details in public issues or include private calculation data or credentials. Report privately with the app, plugin, Python, Qt/RDKit/VTK and OS versions and a minimal reproduction.
