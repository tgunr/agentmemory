---
type: Search
title: Found JevCompactor usage across compaction module
description: search_files for JevCompactor|openrouter_asker|from evals.compaction.jev_arm in *.py
resource: agentmemory://observation/obs_mv2iwrlt_7e8646cf09aa
tags: ["JevCompactor", "openrouter_asker", "evals compaction", "search"]
timestamp: 2026-10-10T15:02:36.732171+00:00
source: agentmemory
session_id: 20261010_095645_2ba18c
importance: 5
confidence: 1
---
# Summary

A code search located all references to JevCompactor, openrouter_asker, and the evals.compaction.jev_arm import. The compactor core lives in jev_arm.py, with consumers in jev_cycles.py, runner.py, and tests in test_compaction_jev_arm.py. This maps the dependency surface of the Jev compaction system.

## Facts
- 12 total matches found across 4 files
- jev_arm.py defines openrouter_asker at line 424 and class JevCompactor at line 448
- jev_arm.py exports JevCompactor, JevOptions, JevUsage, apply_decisions, batch_calls, collect_tool_calls, decide_call, estimate_tokens, fake_asker, fit_state, openrouter_asker, questions_for
- jev_cycles.py imports JevCompactor, JevOptions, collect_tool_calls and instantiates JevCompactor(options=JevOptions())
- runner.py imports JevCompactor, JevOptions and instantiates from spec.get("jev") config
- test_compaction_jev_arm.py imports JevCompactor, JevOptions, fake_asker, message_text and tests with fake_asker

## Concepts
- JevCompactor
- openrouter_asker
- evals compaction

## Files
- `/Users/davec/.hermes/hermes-agent/evals/compaction/jev_arm.py`
- `/Users/davec/.hermes/hermes-agent/evals/compaction/scripts/jev_cycles.py`
- `/Users/davec/.hermes/hermes-agent/evals/compaction/runner.py`
- `/Users/davec/.hermes/hermes-agent/tests/evals/test_compaction_jev_arm.py`

_Importance: 5 · Confidence: 1_
