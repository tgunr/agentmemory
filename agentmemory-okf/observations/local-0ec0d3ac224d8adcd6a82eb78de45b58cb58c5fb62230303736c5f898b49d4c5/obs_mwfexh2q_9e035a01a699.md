---
type: discovery
title: Investigate Gemini thinking configuration logic
description: Searching for thinkingBudget and thinkingLevel implementation in Gemini adapter
resource: agentmemory://observation/obs_mwfexh2q_9e035a01a699
tags: ["Gemini thinkingLevel", "thinkingBudget", "parameter normalization", "model versioning", "discovery"]
timestamp: 2026-11-13T20:11:53.903687+00:00
source: agentmemory
session_id: local-0ec0d3ac224d8adcd6a82eb78de45b58cb58c5fb62230303736c5f898b49d4c5
importance: 6
confidence: 1
---
# Summary

The user searched for how thinking parameters (budget vs level) are handled in the Gemini native adapter. The discovery reveals a version-based logic where newer Gemini models prefer `thinkingLevel` over the deprecated `thinkingBudget`.

## Facts
- Gemini 3+ uses `thinkingLevel` (enum) to steer thinking, while `thinkingBudget` is deprecated for those versions.
- `gemini_uses_thinking_level` detects if a model is Gemini 3.0+ or a `-latest` alias.
- `_THINKING_KEYS` maps camelCase keys (`thinkingBudget`, `includeThoughts`, `thinkingLevel`) to snake_case aliases.
- `_normalize_thinking_config` handles the normalization of these parameters.

## Concepts
- Gemini thinkingLevel
- thinkingBudget
- parameter normalization
- model versioning

## Files
- `agent/gemini_native_adapter.py`
- `agent/transports/chat_completions.py`

_Importance: 6 · Confidence: 1_
