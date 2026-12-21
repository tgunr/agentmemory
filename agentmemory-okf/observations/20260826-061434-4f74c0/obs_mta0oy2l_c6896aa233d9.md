---
type: file_edit
title: Add tq14, tq27, tq-stop exec commands to Hermes config
description: Patch adds TurboQuant model-switch shortcuts alongside existing tq08 in default profile config
resource: agentmemory://observation/obs_mta0oy2l_c6896aa233d9
tags: ["Hermes config.yaml exec commands", "TurboQuant model switching", "tq_switch.sh wrapper script", "YAML patch replace mode", "MLX local model profiles", "file_edit"]
timestamp: 2026-08-26T11:35:23.515045+00:00
source: agentmemory
session_id: 20260826_061434_4f74c0
importance: 5
confidence: 1
---
# Summary

The user extended the Hermes default profile config with additional TurboQuant switch commands (tq14, tq27, tq-stop) mirroring the existing tq08 entry, each shelling out to tq_switch.sh. The patch succeeded and lints clean, but the diff dropped the "skills:" key header, leaving external_dirs at the same indentation level as the exec entries — worth verifying the resulting YAML structure rather than trusting the linter alone.

## Facts
- File edited: /Users/davec/.hermes/profiles/default/config.yaml
- Added three new exec-type entries: tq14 (tq_switch.sh 14), tq27 (tq_switch.sh 27), tq-stop (tq_switch.sh stop)
- All commands invoke bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh with 8/14/27/stop arguments
- Pre-existing tq08 entry (argument 8) was used as the anchor for the patch
- The old_string included the trailing "skills:" key, and the diff shows "skills:" being removed while the new tq entries were inserted at the same 2-space indent level
- Lint reported status ok with empty output
- Patch tool warned the file was previously read with offset/limit pagination (partial view) and should be re-read in full before overwriting

## Concepts
- Hermes config.yaml exec commands
- TurboQuant model switching
- tq_switch.sh wrapper script
- YAML patch replace mode
- MLX local model profiles

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 5 · Confidence: 1_
