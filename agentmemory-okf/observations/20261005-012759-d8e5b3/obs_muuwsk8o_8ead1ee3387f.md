---
type: FileRead
title: Read router.py model selection logic (lines 263-332)
description: /Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py
resource: agentmemory://observation/obs_muuwsk8o_8ead1ee3387f
tags: ["model routing", "provider availability checking", "fallback logic", "OpenAI-style API probing", "fileread"]
timestamp: 2026-10-05T07:09:05.780748+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 6
confidence: 1
---
# Summary

Read core model-selection routing logic from router.py covering provider availability checks and the first-available-for-task fallback walk. This defines how the system selects a live provider/model for task routing, with special handling for keyless Nous probing, env-var auth, and Ollama live-model overlay.

## Facts
- File has 571 total lines; this read covered lines 263-332 (truncated, offset=333 to continue)
- Function _nous_reachable probes a keyless OpenAI-style /models endpoint, caches result for _REACH_TTL seconds, returns False on any error
- Function _provider_available checks provider liveness: 'none' auth probes /models for nous else assumes up; 'env' auth requires the referenced API key present
- Function first_available_for_task walks provider_priority and per-provider model priority lists, returns (provider, model_id, base_url) of first LIVE pick or None; ollama-launch entries require presence in live_ollama
- first_available_for_task is described as the 'best default, fall back for lesser models' walk used by /model-switch; separate scorer _pick is for advisory /route

## Concepts
- model routing
- provider availability checking
- fallback logic
- OpenAI-style API probing

## Files
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py`

_Importance: 6 · Confidence: 1_
