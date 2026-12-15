---
type: CommandRun
title: SSH Shell Command Execution
description: Run shell command to check PATH variables on PVE
resource: agentmemory://observation/obs_mrxhfd9f_020f617a0686
tags: ["shell command", "commandrun"]
timestamp: 2026-07-23T12:23:07.485435+00:00
source: agentmemory
session_id: 20260723_072250_21bfa7
importance: 4
confidence: 1
---
# Summary

The SSH command executed successfully, displaying root and davec PATH variables. Root PATH includes /root/bin and /usr/bin, while davec PATH includes /home/davec/.local/bin and /home/davec/.pyenv.

## Facts
- Command: ssh pve.root "echo 'ROOT PATH:'; echo \$PATH; echo; echo 'DAVEC PATH:'; su - davec -c 'echo \$PATH'"
- Timeout: 15 seconds
- Exit code: 0

## Concepts
- shell command

## Files
- `ssh pve.root`

_Importance: 4 · Confidence: 1_
