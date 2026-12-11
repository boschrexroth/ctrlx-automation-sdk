---
name: install-pxproxy
description: Install and configure Px Proxy as a Windows service for the App Build Environment (QEMU VM).
allowed-tools: shell
---

# Install Px Proxy

Use this skill to install and configure [Px Proxy](https://github.com/genotrance/px) on the local computer for the App Build Environment (QEMU VM).

## Procedure

1. Verify internet connectivity. Do not continue until a connection is available.
2. Query the Windows service with the display name `Px Service (powered by WinSW)`.
   - If it is running, report that Px Proxy is ready and stop.
   - If it is installed but stopped, start it and verify that it reaches the `Running` state. Troubleshoot any startup failure before continuing.
3. If the service is not installed:
   1. Download and extract the latest Px Proxy release whose archive name matches `px-v*windows-amd64.zip`.
   2. Download `WinSW-x64.exe` and place it in the extracted Px Proxy directory.
   3. Ask the user for every required value in the WinSW XML `<serviceaccount>` section before creating the service configuration. Do not request, display, or persist the account password beyond what is required to configure the local service.
   4. Create `WinSW-x64.xml` alongside `WinSW-x64.exe`. Configure it according to the [WinSW service instructions](https://github.com/genotrance/px/blob/master/docs/installation.md#running-as-a-windows-service-using-winsw), including:
      - the Px executable path and required proxy arguments;
      - a service name and display name of `Px Service (powered by WinSW)`;
      - the user-provided `<serviceaccount>` values.
   5. Install the service with `WinSW-x64.exe install WinSW-x64.xml`, then start it with `WinSW-x64.exe start WinSW-x64.xml`. Use an elevated shell if Windows denies the operation.
   6. Query the service again and confirm that `Px Service (powered by WinSW)` is installed and has the `Running` status.
