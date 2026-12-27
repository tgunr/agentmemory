---
type: Search
title: No "kilocode" entry in model_metadata.py context map
description: Searched agent/model_metadata.py for kilocode and 65536-related constants
resource: agentmemory://observation/obs_munxy19s_0a51381f4d69
tags: ["model metadata context windows", "max output tokens cap parsing", "search"]
timestamp: 2026-09-30T10:06:57.517428+00:00
source: agentmemory
session_id: 20260930_044653_66ee9d
importance: 4
confidence: 1
---
# Summary

The search confirmed that "kilocode" is not present as a key in model_metadata.py, so the kilocode model's context/output limits must be resolved elsewhere (likely via provider defaults or a different registry). The 65536 references are generic cap-parsing constants, not kilocode-specific.

## Facts
- grep for "kilocode" in /Users/davec/.hermes/hermes-agent/agent/model_metadata.py returned no matches
- grep for "65536|65000|65_536" returned multiple matches around lines 347, 357, 1273, 1299-1311, 1338, 1379
- Lines 347 and 357 contain context-window size dictionaries (solar-open2: 262144, Qwen/Qwen3.5-397B-A17B: 131072, deepseek-ai/DeepSeek-V3.2: 65536)
- Lines 1299-1379 contain max-output-token cap parsing logic referencing 65536

## Concepts
- model metadata context windows
- max output tokens cap parsing

## Files
- `/Users/davec/.hermes/hermes-agent/agent/model_metadata.py`

_Importance: 4 · Confidence: 1_
