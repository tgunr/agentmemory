---
type: FileRead
title: Read router.py model selection logic (lines 333-442)
description: /Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py
resource: agentmemory://observation/obs_muuwsywg_6d0bf70e679f
tags: ["model selection routing", "LLM provider scoring", "Python", "fileread"]
timestamp: 2026-10-05T07:09:24.781217+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 4
confidence: 1
---
# Summary

Read a segment of router.py containing the core model-selection routing logic: live-data merging for Ollama, a multi-factor scoring function, and the main _pick entry point. The file is truncated, with more content available from offset 443. This matters because it defines how the autonomous agent chooses LLM providers and models based on task type, tier, tool needs, context length, and recency.

## Facts
- File is 571 total lines, 20858 bytes; read returned lines 333-442 and is truncated
- _merge_live_data overlays live Ollama data on the registry; hosted providers (kilocode, nous) return registry as-is
- _score computes selection score using tier distance, task fit, tool reliability, context length, VRAM cost, quality bonus, local-first bias, and recency bonus
- _pick returns (provider, model_id, reason); detects needs_tools via regex and prompt_long if prompt exceeds 2000 chars
- _load_recent reads recent model usage from _RECENT_PATH; _recency_bonus gives 3.0-i bonus for models in the top 3 recent entries

## Concepts
- model selection routing
- LLM provider scoring
- Python

## Files
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py`

_Importance: 4 · Confidence: 1_
