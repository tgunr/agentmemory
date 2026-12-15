---
type: file_write
title: Create GitKraken status reproduction script
description: Writing reproduction script for stuck git status in OpenWarp
resource: agentmemory://observation/obs_mxolyt0g_a5e5ebe522dc
tags: ["git reproduction", "Git LFS filter-process", "pkt-line protocol", "process group management", "file_write"]
timestamp: 2026-12-15T11:18:31.264270+00:00
source: agentmemory
session_id: local-75bdd1d4ab62bfb58cf1abff766f64b51d46aae65705d32067d8532192a74a4c
importance: 6
confidence: 1
---
# Summary

A reproduction script was created to isolate why GitKraken's embedded Git hangs during status operations in the OpenWarp repository. The script compares packaged Git/LFS behavior against system-installed alternatives.

## Facts
- The script attempts to reproduce a stuck `git status` issue observed in GitKraken.
- It tests three scenarios: packaged Git/LFS, packaged Git with LFS disabled via cat, and system Git/LFS.
- Uses `GIT_TRACE_PACKET=1` to debug the pkt-line protocol and LFS filter-process.
- Enforces a 30s timeout and kills the process group on hang.

## Concepts
- git reproduction
- Git LFS filter-process
- pkt-line protocol
- process group management

## Files
- `/Users/davec/.hermes/profiles/free/cache/scratch/repro_gitkraken_status.py`

_Importance: 6 · Confidence: 1_
