---
type: FileRead
title: Read moa_loop.py lines 155-194: _RefAccounting and reference prompts
description: /Users/davec/.hermes/hermes-agent/agent/moa_loop.py
resource: agentmemory://observation/obs_mugdb5v8_1adb586e807c
tags: ["Mixture of Agents (MoA)", "_RefAccounting dataclass", "reference advisor system prompt", "tool result budgeting", "fileread"]
timestamp: 2026-09-25T02:54:54.833890+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 4
confidence: 1
---
# Summary

Read a section of the MoA loop agent file revealing the _RefAccounting dataclass for tracking per-reference usage/cost/trace, plus constants for tool result budgeting and the reference advisor system prompt that prevents advisors from claiming tool execution capability in a Mixture of Agents process.

## Facts
- File has 1481 total lines, 77870 bytes; read offset 155 limit 40 (lines 155-194), truncated
- _RefAccounting dataclass defined at line 156 with slots=True; tracks per-reference usage, cost_usd, cost_status, cost_source, messages, output, model, provider, temperature
- _REFERENCE_TOOL_RESULT_BUDGET = 4000 at line 179; tool calls kept full, results head+tail previewed
- _REFERENCE_SYSTEM_PROMPT at line 183 frames reference advisors in Mixture of Agents process as non-acting advisors that cannot call tools or execute actions
- Output truncated; hint to continue at offset=195

## Concepts
- Mixture of Agents (MoA)
- _RefAccounting dataclass
- reference advisor system prompt
- tool result budgeting

## Files
- `/Users/davec/.hermes/hermes-agent/agent/moa_loop.py`

_Importance: 4 · Confidence: 1_
