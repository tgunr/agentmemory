---
type: file_edit
title: Update Diagnostic Workflow in SKILL.md
description: Enhancing troubleshooting steps for wedged TurboQuant servers
resource: agentmemory://observation/obs_mtbm92vt_32bf4dbea097
tags: ["wedged-but-alive server", "QJL deadlock", "process recovery", "KV cache path", "MLX serving", "file_edit"]
timestamp: 2026-08-27T14:26:40.981750+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 5
confidence: 1
---
# Summary

The diagnostic workflow in the documentation was significantly expanded to provide more robust troubleshooting for hanging TurboQuant servers. It now includes specific commands for verifying server health, safe process recovery, and disambiguating between different types of hangs (QJL deadlock vs. gateway interference).

## Facts
- Introduced "Step 0" to differentiate between a listening server and a "wedged-but-alive" server using curl/lsof.
- Added logic to disambiguate between QJL kernel deadlocks (fixable via fast=True) and gateway kickstart wedges.
- Provided a safer recovery method using exact-PID kill via pgrep instead of pkill -f to avoid killing SSH sessions.
- Included direct generation testing using faulthandler for deep debugging.
- Added verification steps for server launch flags like --prompt-concurrency and --metal-cache-limit-gb.

## Concepts
- wedged-but-alive server
- QJL deadlock
- process recovery
- KV cache path
- MLX serving

## Files
- `/Users/davec/.hermes/skills/mlops/turboquant-mlx-serving/SKILL.md`

_Importance: 5 · Confidence: 1_
