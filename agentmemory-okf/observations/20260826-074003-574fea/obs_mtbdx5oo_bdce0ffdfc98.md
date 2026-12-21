---
type: file_edit
title: Update TurboQuant-MLX serve-debug skill doc to cover all model sizes
description: SKILL.md patch for /Users/davec/.hermes/skills/mlops/tq-serve-debug/SKILL.md
resource: agentmemory://observation/obs_mtbdx5oo_bdce0ffdfc98
tags: ["TurboQuant-MLX local server debugging", "tq_switch.sh model switching", "MLX model serving", "file_edit"]
timestamp: 2026-08-27T10:33:27.810341+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 3
confidence: 1
---
# Summary

A patch updated the TurboQuant-MLX local server hang troubleshooting skill to clarify it applies to all model sizes (8B, 14B, 27B), corrected an incorrect /tq08 reference to /tq8, and documented shared infrastructure (tq_switch.sh, port :8000, double-spawn/memory-pressure failure modes). This improves diagnostic accuracy for users reporting model hangs across any TurboQuant size.

## Facts
- File edited: /Users/davec/.hermes/skills/mlops/tq-serve-debug/SKILL.md
- Title expanded to "tq-serve-debug — TurboQuant-MLX local server hangs (any model size: 8B / 14B / 27B)"
- Changed /tq08 reference to /tq8 in the "When to Use" section
- Added paragraph stating 8B, 14B, and 27B share the same tq_switch.sh, :8000 port, and double-spawn/memory-pressure failure modes; only model id changes via MODELS array in tq_switch.sh
- Patch applied successfully via replace mode; lint skipped for .md files

## Concepts
- TurboQuant-MLX local server debugging
- tq_switch.sh model switching
- MLX model serving

## Files
- `/Users/davec/.hermes/skills/mlops/tq-serve-debug/SKILL.md`

_Importance: 3 · Confidence: 1_
