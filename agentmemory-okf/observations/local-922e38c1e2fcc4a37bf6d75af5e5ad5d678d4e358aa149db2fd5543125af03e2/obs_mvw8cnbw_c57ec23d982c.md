---
type: CommandRun
title: Extracted context_usage_fields from context_breakdown.py
description: grep output showing context usage tracking functions in Hermes agent
resource: agentmemory://observation/obs_mvw8cnbw_c57ec23d982c
tags: ["context usage tracking", "token estimation", "context breakdown categories", "commandrun"]
timestamp: 2026-10-31T10:00:07.192615+00:00
source: agentmemory
session_id: local-922e38c1e2fcc4a37bf6d75af5e5ad5d678d4e358aa149db2fd5543125af03e2
importance: 5
confidence: 1
---
# Summary

A terminal grep extracted the context_usage_fields function and related context breakdown code from the Hermes agent codebase. This shows how the agent tracks and displays context window usage, including token estimation across categories and whether usage is provider-reported or estimated. The code supports both frozen breakdowns (without an agent) and live agent session breakdowns.

## Facts
- File: /Users/davec/.hermes/hermes-agent/agent/context_breakdown.py
- Function context_usage_fields at line 130 returns current occupancy only; lifetime throughput is never a context fallback
- Returns dict with context_used, context_max, context_percent, context_source, context_estimated keys
- context_estimated is true when source != "provider_usage"
- _categories function at line 143 builds token breakdown by category: system_prompt, tool_definitions, rules, skills, mcp, subagent_definitions, memory, conversation
- compute_session_context_breakdown at line 175 returns Cursor-style context usage breakdown for one live agent using anchored_context_tokens and build_system_prompt_parts

## Concepts
- context usage tracking
- token estimation
- context breakdown categories

## Files
- `/Users/davec/.hermes/hermes-agent/agent/context_breakdown.py`

_Importance: 5 · Confidence: 1_
