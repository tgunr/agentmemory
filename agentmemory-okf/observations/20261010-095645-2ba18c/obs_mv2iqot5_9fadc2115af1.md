---
type: Search
title: Searched for Jev references across Python files
description: Content search for "Jev" in hermes-agent directory
resource: agentmemory://observation/obs_mv2iqot5_9fadc2115af1
tags: ["Jev compaction", "JevCompactor", "TypeSafe System One", "conversation compaction", "jev_arm.py", "search"]
timestamp: 2026-10-10T14:57:53.173834+00:00
source: agentmemory
session_id: 20261010_095645_2ba18c
importance: 5
confidence: 1
---
# Summary

A content search for "Jev" across Python files in the hermes-agent directory returned 32 matches spanning 5 files. The results reveal a compaction system centered on JevCompactor, JevOptions, and JevUsage classes in evals/compaction/jev_arm.py, with supporting policies, simulation scripts, a runner integration, and offline tests using a fake asker. This indicates Jev is a scoring mechanism used to decide which tool calls and results to retain or drop during conversation compaction.

## Facts
- Search pattern "Jev" matched 32 total results across 5 Python files
- Key files: evals/compaction/jev_arm.py (core implementation), evals/compaction/policies.py, evals/compaction/scripts/jev_cycles.py, evals/compaction/runner.py, tests/evals/test_compaction_jev_arm.py
- JevCompactor, JevOptions, and JevUsage classes are defined in jev_arm.py
- Jev is described as TypeSafe's "System One" model for scoring tool calls/results
- Tests use a fake_asker offline substitute for Jev
- JevCompactor has apply_decisions, batch_calls, collect_tool_calls, fit_state, and decide_call functions

## Concepts
- Jev compaction
- JevCompactor
- TypeSafe System One
- conversation compaction
- jev_arm.py

## Files
- `/Users/davec/.hermes/hermes-agent/evals/compaction/jev_arm.py`
- `/Users/davec/.hermes/hermes-agent/evals/compaction/policies.py`
- `/Users/davec/.hermes/hermes-agent/evals/compaction/scripts/jev_cycles.py`
- `/Users/davec/.hermes/hermes-agent/evals/compaction/runner.py`
- `/Users/davec/.hermes/hermes-agent/tests/evals/test_compaction_jev_arm.py`

_Importance: 5 · Confidence: 1_
