---
type: CommandRun
title: Verify sendmail path in login and agent shells
description: Checking command availability across local and remote environments
resource: agentmemory://observation/obs_mxox77da_00afd2c839ad
tags: ["shell environment parity", "SSH tunnel", "PATH discovery", "macOS", "commandrun"]
timestamp: 2026-12-15T16:32:58.894028+00:00
source: agentmemory
session_id: local-d466035dfd1a3c82aff8fc00593e128eb7117021e49b62b1baa79e80a1f13937
importance: 3
confidence: 1
---
# Summary

The command was executed to compare the PATH and command availability for `sendmail` between the current agent environment and a remote login shell via SSH. This confirms that the `sendmail` binary is consistently found in the user's local bin directory on both ends.

## Facts
- The `sendmail` command is located at `/Users/davec/.local/bin/sendmail` in both the local agent shell and the remote login shell.
- The remote machine is running macOS version 27.0 (Build 26A428).
- An SSH tunnel is already active with PID 2990.
- A warning indicates "Boomerang is not installed or setup_tunnel.sh is not executable".

## Concepts
- shell environment parity
- SSH tunnel
- PATH discovery
- macOS

_Importance: 3 · Confidence: 1_
