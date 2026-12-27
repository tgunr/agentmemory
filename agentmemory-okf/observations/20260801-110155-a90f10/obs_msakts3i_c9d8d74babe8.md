---
type: Search
title: Search for models-preset documentation in llama.cpp README
description: Found 3 matches in tools/server/README.md
resource: agentmemory://observation/obs_msakts3i_c9d8d74babe8
tags: ["models-preset", "router server", "CLI flags", "INI configuration", "search"]
timestamp: 2026-08-01T16:19:19.031021+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 3
confidence: 1
---
# Summary

Search across markdown files in the llama.cpp repository found documentation for the --models-preset CLI flag in tools/server/README.md. The flag accepts a path to an INI file of model presets for the router server, is disabled by default, and can also be set via the LLAMA_ARG_MODELS_PRESET environment variable.

## Facts
- Search pattern: models.ini|models-preset|preset_path in *.md files under /Volumes/AI/llama.cpp
- Match 1: line 210 — --models-preset PATH flag documented as "path to INI file containing model presets for the router server" (default disabled, env LLAMA_ARG_MODELS_PRESET)
- Match 2: line 1444 — mentions "Custom preset (set via the --models-preset argument)" as option 3
- Match 3: line 1497 — usage example: llama-server --models-preset ./my-models.ini

## Concepts
- models-preset
- router server
- CLI flags
- INI configuration

## Files
- `/Volumes/AI/llama.cpp/tools/server/README.md`

_Importance: 3 · Confidence: 1_
