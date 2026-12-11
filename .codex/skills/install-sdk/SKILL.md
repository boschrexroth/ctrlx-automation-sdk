---
name: install-sdk
description: Install the ctrlX Automation SDK on the App Build Environment (QEMU VM).
allowed-tools: shell
---

# Install the ctrlX Automation SDK

Use this skill to install the ctrlX Automation SDK on the App Build Environment (QEMU VM) by executing required scripts.
Ask the user to install optional programming language scripts, if they are not installed yet.

## Procedure

Follow instructions in [README](https://raw.githubusercontent.com/boschrexroth/ctrlx-automation-sdk/main/README.md).

1. Clone and Install the ctrlX AUTOMATION SDK: This creates the directory `~/ctrlx-automation-sdk/` in the App Build Environment and installs the SDK.
2. The scripts to be executed can be found in the directory `~/ctrlx-automation-sdk/scripts/` of the App Build Environment (QEMU VM).
3. Install the required VS Code extensions from the marketplace:
   - C/C++
   - CMake
4. Ask the user which optional language toolchains they need and install only the selected ones:
   - Go
   - C# Dev Kit
   - Python
   - Java
   - Kotlin
   - rust-analyzer
5. Confirm the environment is ready:
   - SDK path exists;
   - setup scripts completed successfully;
   - required VS Code extensions are installed;
   - no unresolved install error remains.