---
type: FileRead
title: Read llama.cpp preset implementation
description: Inspecting common/preset.cpp for preset loading logic
resource: agentmemory://observation/obs_msakz5bk_fa5f8654e1fd
tags: ["INI parsing", "preset management", "model loading", "whitelist filtering", "C++", "fileread"]
timestamp: 2026-08-01T16:23:29.436650+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 4
confidence: 1
---
# Summary

The user is examining how llama.cpp handles presets, specifically how they are loaded from INI files, caches, or local model directories. This reveals the mechanism for filtering allowed keys and mapping model paths to presets.

## Facts
- The `common_preset_context::load_from_ini` function parses INI files to create presets.
- It implements a whitelist check (`filter_allowed_keys`) if `only_remote_allowed` is true.
- Presets can be global if the name is "*".
- `load_from_cache` generates presets based on cached models using `LLAMA_ARG_HF_REPO`.
- `load_from_models_dir` scans directories for `.gguf` files and identifies `mmproj` files.

## Concepts
- INI parsing
- preset management
- model loading
- whitelist filtering
- C++

## Files
- `/Volumes/AI/llama.cpp/common/preset.cpp`

_Importance: 4 · Confidence: 1_
