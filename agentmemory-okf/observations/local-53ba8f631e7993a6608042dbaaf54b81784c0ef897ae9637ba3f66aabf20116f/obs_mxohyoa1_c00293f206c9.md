---
type: CommandRun
title: Check UV cache size
description: Running du -sh on uv cache directory
resource: agentmemory://observation/obs_mxohyoa1_c00293f206c9
tags: ["uv cache", "SSH port forwarding", "disk usage", "commandrun"]
timestamp: 2026-12-15T09:26:26.665111+00:00
source: agentmemory
session_id: local-53ba8f631e7993a6608042dbaaf54b81784c0ef897ae9637ba3f66aabf20116f
importance: 2
confidence: 1
---
# Summary

The user executed a command to check the disk usage of the uv cache. The cache is quite large at 77GB, which may impact disk space. The command output also revealed failed SSH tunnel attempts and a shell parse error in autojump.zsh.

## Facts
- The uv cache size is approximately 77G.
- Command executed: du -sh ~/.cache/uv 2>/dev/null; echo DONE-uv
- SSH tunnel establishment failed for localhost:22222 -> davec@pve.local:22223 due to port forwarding error.
- System is running macOS 27.0.

## Concepts
- uv cache
- SSH port forwarding
- disk usage

## Files
- `/Users/davec/.cache/uv`

_Importance: 2 · Confidence: 1_
