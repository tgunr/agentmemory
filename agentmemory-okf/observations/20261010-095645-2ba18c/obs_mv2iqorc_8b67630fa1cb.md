---
type: Search
title: Search for JEV compaction config in hermes-agent
description: Searched *.py for pattern fit_state|max_state_tokens|jev
resource: agentmemory://observation/obs_mv2iqorc_8b67630fa1cb
tags: ["JEV compaction", "context compaction", "hermes-agent evals", "search"]
timestamp: 2026-10-10T14:57:53.107053+00:00
source: agentmemory
session_id: 20261010_095645_2ba18c
importance: 5
confidence: 1
---
# Summary

A file search for JEV-related compaction configuration located policy definitions and cycle analysis scripts in the hermes-agent evals directory, revealing multiple JEV compaction engine variants with different thresholds and budgets.

## Facts
- Searched /Users/davec/.hermes/hermes-agent for pattern fit_state|max_state_tokens|jev across Python files
- Found 20 total matches across three file paths
- evals/compaction/policies.py defines JEV policies: jev, jev_tail40, jev_t15, jev_top60k with engines set to "jev" and options like preserve_recent_messages: 40, keep_threshold: 0.15, result_budget_tokens: 60_000
- evals/compaction/scripts/jev_cycles.py imports JevCompactor, JevOptions, collect_tool_calls from evals.compaction.jev_arm
- evals/compaction/scripts/jev_cycles_report.py renders repeated-compaction table from jev_cycles.py outputs

## Concepts
- JEV compaction
- context compaction
- hermes-agent evals

## Files
- `/Users/davec/.hermes/hermes-agent/evals/compaction/policies.py`
- `/Users/davec/.hermes/hermes-agent/evals/compaction/scripts/jev_cycles_report.py`
- `/Users/davec/.hermes/hermes-agent/evals/compaction/scripts/jev_cycles.py`

_Importance: 5 · Confidence: 1_
