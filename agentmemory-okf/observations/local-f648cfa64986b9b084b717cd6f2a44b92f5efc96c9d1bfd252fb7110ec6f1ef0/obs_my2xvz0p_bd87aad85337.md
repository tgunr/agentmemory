---
type: CommandRun
title: Check for himalaya installation and config on host pve
description: Terminal command to locate himalaya binary and ~/.config/himalaya directory
resource: agentmemory://observation/obs_my2xvz0p_bd87aad85337
tags: ["himalaya", "email client", "dotfiles", "host configuration check", "commandrun"]
timestamp: 2026-12-25T12:01:00.937678+00:00
source: agentmemory
session_id: local-f648cfa64986b9b084b717cd6f2a44b92f5efc96c9d1bfd252fb7110ec6f1ef0
importance: 2
confidence: 1
---
# Summary

A terminal command was run to verify whether the himalaya email client is installed and configured on the host. It checked for the binary via `which` and looked for config directories at both `~/.config/himalaya` and `/home/davec/.config/himalaya`. The hostname returned was `pve`; neither the binary nor the config directory exists, indicating himalaya is not installed or configured on this machine.

## Facts
- Executed command: which himalaya; ls -la ~/.config/himalaya 2>&1; hostname; ls /home/davec/.config/himalaya 2>&1 | head
- Hostname returned: pve
- himalaya binary not found (which returned empty output)
- ~/.config/himalaya does not exist
- /home/davec/.config/himalaya does not exist
- Command exit code: 0, status: ok, duration: 2546 ms

## Concepts
- himalaya
- email client
- dotfiles
- host configuration check

## Files
- `/home/davec/.config/himalaya`
- `~/.config/himalaya`

_Importance: 2 · Confidence: 1_
