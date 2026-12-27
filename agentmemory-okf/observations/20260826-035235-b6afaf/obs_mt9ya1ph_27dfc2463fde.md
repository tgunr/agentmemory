---
type: FileRead
title: Read models_dev.py lines 1349-1428 showing model parsing functions
description: /Users/davec/.hermes/hermes-agent/agent/models_dev.py
resource: agentmemory://observation/obs_mt9ya1ph_27dfc2463fde
tags: ["models.dev JSON parsing", "ModelInfo dataclass", "ProviderInfo dataclass", "rich dataclass constructors", "fileread"]
timestamp: 2026-08-26T10:27:49.153520+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 4
confidence: 1
---
# Summary

Read a section of models_dev.py containing rich dataclass constructors that parse raw models.dev JSON into ModelInfo and ProviderInfo dataclasses. The _parse_model_info function handles safe type conversion for context limits, costs, and modalities while mapping boolean capability flags. Content was truncated at line 1428, with a hint to continue at offset 1429.

## Facts
- Read lines 1349-1428 of models_dev.py (offset 1349, limit 80)
- File is 1550 lines total, 60273 bytes, content truncated
- _get_provider_models filters model catalog entries by tool_call support, noise patterns, and hidden-from-provider-catalog status
- _parse_model_info converts raw models.dev JSON dict into ModelInfo dataclass with fields: id, name, family, provider_id, reasoning, tool_call, attachment, temperature, structured_output, open_weights, input/output modalities, context_window, max_output, max_input, costs (input/output/cache_read/cache_write), knowledge_cutoff, release_date, status, interleaved
- _parse_provider_info begins at line 1425, extracting env and models from raw provider dict
- Safe conversions used: int/float with fallback to 0 or None for limits and costs

## Concepts
- models.dev JSON parsing
- ModelInfo dataclass
- ProviderInfo dataclass
- rich dataclass constructors

## Files
- `/Users/davec/.hermes/hermes-agent/agent/models_dev.py`

_Importance: 4 · Confidence: 1_
