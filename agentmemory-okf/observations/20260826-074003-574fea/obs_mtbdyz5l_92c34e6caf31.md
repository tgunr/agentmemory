---
type: file_edit
title: Added model list maintenance section to debug skill
description: SKILL.md patch documenting add/remove procedure for TQ model sizes
resource: agentmemory://observation/obs_mtbdyz5l_92c34e6caf31
tags: ["model size management", "tq_switch.sh", "TurboQuant MLX", "Hermes configuration", "quick_commands profile", "provider models block", "file_edit"]
timestamp: 2026-08-27T10:34:52.655859+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 5
confidence: 1
---
# Summary

A patch added documentation to the tq-serve-debug skill explaining how to add or remove TurboQuant model sizes. The new section describes keeping tq_switch.sh, profile quick_commands, and the Hermes provider config in sync, with an example for adding a 32B model and a cleanup note for removing resident models (~8 GB). This matters because it codifies the multi-file change procedure for managing MLX model aliases.

## Facts
- Patched /Users/davec/.hermes/skills/mlops/tq-serve-debug/SKILL.md
- Inserted "Maintaining the model list (add or remove a TQ size)" section before Verification
- Three sync points: tq_switch.sh MODELS array, each profile's quick_commands, turboquant provider models block (global + profile)
- Adding example: 32B → alias /tq32, entry "32:/path/to/qwen3-32b-tq4", command runs tq_switch.sh 32
- Removing requires deleting from all three places plus freeing ~8 GB via tq_switch.sh stop if resident
- Diagnostic chat/completions test hardcodes 14B id as worked example
- lint status: skipped (no linter for .md files)

## Concepts
- model size management
- tq_switch.sh
- TurboQuant MLX
- Hermes configuration
- quick_commands profile
- provider models block

## Files
- `/Users/davec/.hermes/skills/mlops/tq-serve-debug/SKILL.md`

_Importance: 5 · Confidence: 1_
