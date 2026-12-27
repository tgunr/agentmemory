---
type: CommandRun
title: Inspect kilo schema for AgentConfig and model limits
description: Read /tmp/kilo-schema2.json via Python
resource: agentmemory://observation/obs_mujtenr1_8a974f0353c0
tags: ["JSON schema inspection", "AgentConfig", "provider model limits", "cost metadata", "commandrun"]
timestamp: 2026-09-27T12:48:50.362859+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 3
confidence: 1
---
# Summary

The schema inspection confirmed AgentConfig does not define compaction. It also documented provider model metadata fields, including required context/output limits and cost fields for input, output, cache_read, and cache_write.

## Facts
- AgentConfig properties: model, variant, temperature, top_p, prompt, tools, disable, description, mode, hidden, options, color, steps, maxSteps, permission.
- AgentConfig has no compaction property.
- Provider model properties include id, name, family, release_date, attachment, reasoning, temperature, tool_call, interleaved, cost, limit, modalities, experimental, status, provider, options, headers, variants.
- limit is an object with required context and output, optional input, and no additional properties.
- cost is an object with input, output, cache_read, and cache_write numeric fields.

## Concepts
- JSON schema inspection
- AgentConfig
- provider model limits
- cost metadata

## Files
- `/tmp/kilo-schema2.json`

_Importance: 3 · Confidence: 1_
