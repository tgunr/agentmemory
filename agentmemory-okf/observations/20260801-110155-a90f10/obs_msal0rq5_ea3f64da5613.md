---
type: Search
title: Search for model preset loading logic
description: Searching llama.cpp server tools for INI loading and preset patterns
resource: agentmemory://observation/obs_msal0rq5_ea3f64da5613
tags: ["INI file loading", "model presets", "server-side configuration", "cpp", "search"]
timestamp: 2026-08-01T16:24:45.094906+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 5
confidence: 1
---
# Summary

Searched for patterns related to model presets and INI loading within the llama.cpp server tools. Identified the specific implementation in server-models.cpp where custom presets are loaded from an INI file.

## Facts
- Found 5 matches in /Volumes/AI/llama.cpp/tools/server/server-models.cpp
- The code uses ctx_preset.load_from_ini to load custom presets from a path specified by base_params.models_preset
- Logging includes info on cached models, local model presets, and custom model presets

## Concepts
- INI file loading
- model presets
- server-side configuration
- cpp

## Files
- `/Volumes/AI/llama.cpp/tools/server/server-models.cpp`

_Importance: 5 · Confidence: 1_
