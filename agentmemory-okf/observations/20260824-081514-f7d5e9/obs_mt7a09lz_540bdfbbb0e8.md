---
type: file_edit
title: Updated 27B model context length in wire_profiles.py
description: Edit to /Users/davec/MCP_Local/turboquant-mlx-work/wire_profiles.py config generator
resource: agentmemory://observation/obs_mt7a09lz_540bdfbbb0e8
tags: ["CommentedMap", "ruamel.yaml config generation", "model context length per model size", "quick commands / model switching", "turboquant MLX profiles", "file_edit"]
timestamp: 2026-08-24T13:32:49.700026+00:00
source: agentmemory
session_id: 20260824_081514_f7d5e9
importance: 5
confidence: 1
---
# Summary

A config generator for turboquant model profiles was patched so 27B models get a 262144-token context length while other models keep 32768. This is needed because the previous fixed value would under-allocate context for the larger 27B model. The edit also touches quick-command entries that invoke tq_switch.sh to switch quantization/model variants.

## Facts
- In /Users/davec/MCP_Local/turboquant-mlx-work/wire_profiles.py, models[model_id] context_length is now 262144 when model_id contains "27B", otherwise 32768; previously it was hardcoded to 32768 for every model.
- The turboquant provider block sets api, api_key "not-needed", default_model to model_id, discover_models False, name, and a models CommentedMap keyed by model_id.
- quick_commands now include tq14 and tq27 entries of type exec; tq14 runs "bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh 14", and tq27 begins an exec entry whose command is truncated in the tool output.
- The file being edited is 59 lines total; the edit applies around line 27 and the surrounding code was read from line 27.

## Concepts
- CommentedMap
- ruamel.yaml config generation
- model context length per model size
- quick commands / model switching
- turboquant MLX profiles

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/wire_profiles.py`

_Importance: 5 · Confidence: 1_
