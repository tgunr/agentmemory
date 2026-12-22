---
type: Search
title: Searched provider_priority in router.py
description: model-selection-routing/scripts/router.py
resource: agentmemory://observation/obs_muuwrwmr_a7eb04725a15
tags: ["provider priority routing", "model selection fallback", "live model availability check", "search"]
timestamp: 2026-10-05T07:08:35.184467+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 5
confidence: 1
---
# Summary

A file search for "provider_priority" in router.py returned 58 matches, truncated after 10. The visible content shows routing logic that walks provider priority lists to select the first live model, used by the /model-switch endpoint, distinct from the advisory _pick scorer for /route. This reveals the live-model fallback mechanism in the autonomous AI agents skill.

## Facts
- Searched pattern "provider_priority" in /Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py
- Total match count: 58; results truncated, only first 10 shown
- Matches found at lines 304-313 describing a function that walks providers_meta + priority lists to return first LIVE pick
- Function returns (provider, model_id, base_url) or None if nothing available
- Used by /model-switch as "best default, fall back for lesser models" walk; separate from _pick scorer used for /route advisory
- live_ollama maps model_name -> metadata for installed Ollama models; ollama-launch priority entries skipped unless present in live_ollama
- Hint suggests using offset=10 or narrower pattern/file_glob to see remaining matches

## Concepts
- provider priority routing
- model selection fallback
- live model availability check

## Files
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py`

_Importance: 5 · Confidence: 1_
