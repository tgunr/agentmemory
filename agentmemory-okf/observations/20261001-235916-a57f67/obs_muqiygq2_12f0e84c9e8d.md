---
type: CommandRun
title: Token overhead measurement script executed
description: Ran measure_token_overhead.py to assess per-tool token consumption in flight and actually called
resource: agentmemory://observation/obs_muqiygq2_12f0e84c9e8d
tags: ["token overhead measurement", "tool usage telemetry", "context window budgeting", "commandrun"]
timestamp: 2026-10-02T05:30:41.832781+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 5
confidence: 1
---
# Summary

A diagnostic Python script was run to measure token overhead per tool, revealing which tools consume the most context tokens while in flight versus which are actually invoked most frequently. The data shows terminal as the most frequently called tool while tool_search leads in token overhead among in-flight tools. This information can inform context management and tool optimization decisions.

## Facts
- Script path: /Users/davec/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/measure_token_overhead.py
- 80 distinct tools were in flight during measurement
- Highest in-flight token consumers: tool_search (2,896 tok), cronjob (1,909 tok), computer_use (1,686 tok)
- Most actually called tools: terminal (597 calls), read_file (152 calls), search_files (121 calls), patch (61 calls)
- Command exited with code 0 and no errors

## Concepts
- token overhead measurement
- tool usage telemetry
- context window budgeting

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/measure_token_overhead.py`

_Importance: 5 · Confidence: 1_
