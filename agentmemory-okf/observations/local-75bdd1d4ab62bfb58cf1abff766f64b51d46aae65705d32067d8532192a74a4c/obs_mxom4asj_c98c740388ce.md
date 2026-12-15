---
type: CommandRun
title: Kill hung GitKraken processes
description: Running cleanup script to terminate unresponsive GitKraken and git-lfs processes
resource: agentmemory://observation/obs_mxom4asj_c98c740388ce
tags: ["process management", "SIGTERM", "SIGKILL", "GitKraken", "git-lfs", "commandrun"]
timestamp: 2026-12-15T11:22:47.587295+00:00
source: agentmemory
session_id: local-75bdd1d4ab62bfb58cf1abff766f64b51d46aae65705d32067d8532192a74a4c
importance: 3
confidence: 1
---
# Summary

The agent ran a specialized Python script to forcefully terminate a hung instance of GitKraken. The script attempted a graceful shutdown with SIGTERM before escalating to SIGKILL for the main process, though some residual processes were still detected.

## Facts
- Executed python script: /Users/davec/.hermes/profiles/free/cache/scratch/kill_hung_gitkraken.py
- Targeted multiple GitKraken processes including Electron helpers and git-lfs filter-processes
- Attempted SIGTERM on 13 processes, including PID 40922 (main GitKraken app)
- Used SIGKILL on PID 40922 after it failed to terminate via SIGTERM
- Post-cleanup: some processes (PIDs 52000, 52622) still appeared in the final scan

## Concepts
- process management
- SIGTERM
- SIGKILL
- GitKraken
- git-lfs

## Files
- `/Users/davec/.hermes/profiles/free/cache/scratch/kill_hung_gitkraken.py`

_Importance: 3 · Confidence: 1_
