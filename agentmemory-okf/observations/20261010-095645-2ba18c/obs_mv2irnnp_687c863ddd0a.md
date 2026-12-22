---
type: Search
title: Search finds JEV compaction and TypeSafe references across 21 Python files
description: Searched *.py for JEV_/jev_/_jev/typesafe/TypeSafe patterns in hermes-agent
resource: agentmemory://observation/obs_mv2irnnp_687c863ddd0a
tags: ["JEV compaction", "TypeSafe Jev model", "evals/compaction", "JevCompactor", "openrouter_asker", "search"]
timestamp: 2026-10-10T14:58:38.337181+00:00
source: agentmemory
session_id: 20261010_095645_2ba18c
importance: 4
confidence: 1
---
# Summary

A content search across Python files in the hermes-agent directory found 21 matches for JEV/TypeSafe-related patterns, revealing a compaction evaluation system centered on TypeSafe's Jev "System One" model (~typesafe/jev-latest). The search surfaced core implementation in jev_arm.py, policy definitions in policies.py, cycle-reporting scripts, runner integration, and corresponding tests.

## Facts
- 21 total matches found across multiple Python files
- evals/compaction/jev_arm.py defines JevCompactor, JevOptions, collect_tool_calls, openrouter_asker, and OPENROUTER_JEV_MODEL = "~typesafe/jev-latest"
- evals/compaction/policies.py defines compaction policies jev_tail40, jev_t15, jev_top60k
- evals/compaction/scripts/jev_cycles.py runs repeated-compaction cycles and tracks total_jev_usd
- evals/compaction/runner.py uses JevCompactor with jev_fallback and jev_stats
- tests/evals/test_compaction_jev_arm.py tests jev_arm invariants
- tests/agent/test_summarize_tool_result_type_safety.py contains TestDisplayPreviewTypeSafety class

## Concepts
- JEV compaction
- TypeSafe Jev model
- evals/compaction
- JevCompactor
- openrouter_asker

## Files
- `/Users/davec/.hermes/hermes-agent/evals/compaction/jev_arm.py`
- `/Users/davec/.hermes/hermes-agent/evals/compaction/policies.py`
- `/Users/davec/.hermes/hermes-agent/evals/compaction/scripts/jev_cycles.py`
- `/Users/davec/.hermes/hermes-agent/evals/compaction/scripts/jev_cycles_report.py`
- `/Users/davec/.hermes/hermes-agent/evals/compaction/runner.py`
- `/Users/davec/.hermes/hermes-agent/tests/evals/test_compaction_jev_arm.py`
- `/Users/davec/.hermes/hermes-agent/tests/agent/test_summarize_tool_result_type_safety.py`

_Importance: 4 · Confidence: 1_
