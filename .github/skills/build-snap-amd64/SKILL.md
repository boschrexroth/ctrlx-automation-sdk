---
name: build-snap-amd64
description: Create an AMD64 Snap package of an application.
allowed-tools: shell
---

# Create an AMD64 Snap Package

Use this skill to create a Snap package for AMD64 architecture. 
This is useful for distributing applications in a containerized format that can run on various Linux distributions.

## Procedure
1. Use the provided script `build-snap-amd64.sh` to build the Snap package.

## Examples
- Example usage: `./build-snap-amd64.sh`

## Guidelines
- Prerequisites: This skill should only be run in a subfolder of a directory that contains a `snap` folder with a valid `snapcraft.yaml` file.
- Ignore snapcraft warnings.