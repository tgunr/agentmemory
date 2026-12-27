---
type: Search
title: Found Jev compaction engine configurations and simulation scripts
description: Searched Hermes agent Python files for Jev-related compaction code
resource: agentmemory://observation/obs_mv2isfh9_2c8c08f5d000
tags: ["Jev compaction engine", "Hermes agent memory compaction", "evals/compaction", "search"]
timestamp: 2026-10-10T14:59:14.393847+00:00
source: agentmemory
session_id: 20261010_095645_2ba18c
importance: 5
confidence: 1
---
# Summary

A content search across Hermes agent Python files surfaced the Jev compaction engine infrastructure, including named policy configurations in policies.py and cycle simulation/reporting scripts. This reveals how the system evaluates and benchmarks Jev-based memory compaction against recency-based approaches over repeated compaction cycles.

## Facts
- evals/compaction/policies.py defines Jev engine policies: "jev", "jev_tail40" (preserve_recent_messages: 40), "jev_t15" (keep_threshold: 0.15), "jev_top60k" (select: jev, result_budget_tokens: 60_000)
- evals/compaction/scripts/jev_cycles.py simulates repeated Jev compaction over growing sessions using JevCompactor, JevOptions, and collect_tool_calls
- evals/compaction/scripts/jev_cycles_report.py renders repeated-compaction tables from jev_cycles.py outputs
- The Jev compaction mechanism scores every tool call/result and drops stale ones based on keep_result judgments
- Cost tracking exists for Jev compaction cycles via jc.usage.cost_usd

## Concepts
- Jev compaction engine
- Hermes agent memory compaction
- evals/compaction

## Files
- `/Users/davec/.hermes/hermes-agent/evals/compaction/policies.py`
- `/Users/davec/.hermes/hermes-agent/evals/compaction/scripts/jev_cycles.py`
- `/Users/davec/.hermes/hermes-agent/evals/compaction/scripts/jev_cycles_report.py`

_Importance: 5 · Confidence: 1_
