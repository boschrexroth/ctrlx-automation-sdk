---
name: setup-ssh
description: Set up SSH for the local computer for the App Build Environment (QEMU VM) using public key authentication.
allowed-tools: shell
---

# Set Up SSH

Use this skill to set up SSH to connect with the remote server on the App Build Environment (QEMU VM) using public key authentication. The App Build Environment (QEMU VM) requires SSH access for remote management and SDK development tasks.

The default port is 10022. Ask the user whether to use the default port or specify a different port. Use user 'boschrexroth'. Prompt for password 'boschrexroth' 
for all SSH commands during the SSH setup.
Replace `<port>` with the actual port number in the commands below.

## Execution environment

This skill needs to be used in Chat instead of a sandboxed agent CLI, because of being prompted for password during SSH setup.

## Procedure

1. Verify if the 'Remote-SSH' plugin is installed in VSCode development environment.
   - If it is not installed, install it from the VSCode marketplace.

2. Check if the App Build Environment (QEMU VM) is already running and accessible with SSH, using public key authentication.
   - Ensure that the connection is established without prompting for a password, indicating that the SSH key is being used successfully. Stop if the connection works as expected.

   ```
   ssh -p <port> boschrexroth@127.0.0.1
   ```

3. Delete an existing entry in .ssh\known_hosts for this host and port (avoids a stale/mismatched host key blocking the connection):
      ```
      ssh-keygen.exe -R [127.0.0.1]:<port>
      ```

4. Generate an SSH key pair (ed25519) if one does not already exist. Use `-f`/`-N ""` so the command is non-interactive and never overwrites an existing key:
      ```
      if not exist "%USERPROFILE%\.ssh\id_ed25519" ssh-keygen -t ed25519 -f "%USERPROFILE%\.ssh\id_ed25519" -N ""
      ```
5. Add the public key to the remote server's `~/.ssh/authorized_keys` file:

   
   1. Create the '~/.ssh' folder with correct permissions (trusts the host key for this session, so later commands don't need `StrictHostKeyChecking no`).
      ssh -o "StrictHostKeyChecking no" -p <port> boschrexroth@127.0.0.1 "mkdir -p ~/.ssh && chmod 700 ~/.ssh"
      ```

   2. Transfer the public SSH key. 
      ```
      scp -P <port> %USERPROFILE%\.ssh\id_ed25519.pub boschrexroth@127.0.0.1:~/.ssh/id_ed25519.pub
      ```

   3. Append the public key to the remote server's `~/.ssh/authorized_keys` file (skips the append if the key is already present, avoiding duplicates on reruns) and set the required permissions.
      ```
      ssh -p <port> boschrexroth@127.0.0.1 "grep -qxFf ~/.ssh/id_ed25519.pub ~/.ssh/authorized_keys 2>/dev/null || cat ~/.ssh/id_ed25519.pub >> ~/.ssh/authorized_keys; chmod 600 ~/.ssh/authorized_keys"
      ```
      
6. Configure the VSCode 'Remote-SSH' plugin to use the generated SSH key for connecting to the remote server.
   - Open the VSCode command palette and select 'Remote-SSH: Add New SSH Host'.
   - Enter the SSH connection details and select the generated SSH key when prompted.
   - Save the configuration and connect to the remote server to verify the setup.

7. Verify that the SSH key is being used for authentication:
   - Open a terminal in VSCode and connect to the remote server using the configured SSH host.
   - Ensure that the connection is established without prompting for a password, indicating that the SSH key is being used successfully.