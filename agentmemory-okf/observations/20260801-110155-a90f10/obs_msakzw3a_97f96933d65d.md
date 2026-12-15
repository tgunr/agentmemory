---
type: Search
title: Search for GPU and preset parameters in llama.cpp common
description: Searching common directory for model loading and GPU layer configuration
resource: agentmemory://observation/obs_msakzw3a_97f96933d65d
tags: ["argument parsing", "GPU acceleration", "n-gpu-layers", "preset options", "search"]
timestamp: 2026-08-01T16:24:04.053754+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 4
confidence: 1
---
# Summary

The search identified the locations of argument parsing logic for GPU layers, draft GPU layers, and presets within the common utility directory. This helps map how command-line arguments are mapped to internal parameters.

## Facts
- Found 5 matches across /Volumes/AI/llama.cpp/common/
- arg.cpp contains definitions for -ngl/--gpu-layers and -ngld/--gpu-layers-draft
- arg.cpp defines load-on-startup parameter
- preset.cpp contains common_params_add_preset_options function call

## Concepts
- argument parsing
- GPU acceleration
- n-gpu-layers
- preset options

## Files
- `/Volumes/AI/llama.cpp/common/preset.cpp`
- `/Volumes/AI/llama.cpp/common/arg.cpp`

_Importance: 4 · Confidence: 1_
