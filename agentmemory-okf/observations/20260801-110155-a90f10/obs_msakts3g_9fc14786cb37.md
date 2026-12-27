---
type: Search
title: Search for model preset references in llama.cpp
description: Found 4 matches across preset.cpp and arg.cpp
resource: agentmemory://observation/obs_msakts3g_9fc14786cb37
tags: ["model preset parsing", "CLI argument parsing", "remote preset via -hf", "search"]
timestamp: 2026-08-01T16:19:19.031425+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 4
confidence: 1
---
# Summary

A search across *.cpp files in llama.cpp found 4 references to model preset logic. The preset parsing flow involves a two-pass parse in arg.cpp: first to resolve remote presets via -hf, then to override preset values with CLI args. The --models-preset CLI option accepts a PATH argument.

## Facts
- common/preset.cpp:453 throws "failed to parse CLI arguments into preset"
- common/arg.cpp:539 parses first time to get -hf option (used for remote preset)
- common/arg.cpp:553 re-parses CLI args to override preset values
- common/arg.cpp:2979 defines --models-preset option with PATH argument

## Concepts
- model preset parsing
- CLI argument parsing
- remote preset via -hf

## Files
- `/Volumes/AI/llama.cpp/common/preset.cpp`
- `/Volumes/AI/llama.cpp/common/arg.cpp`

_Importance: 4 · Confidence: 1_
