---
type: Search
title: evals.compaction imports found across 4 Python files
description: Search for from evals.compaction|import evals|evals\.compaction in *.py
resource: agentmemory://observation/obs_mv2iwed8_fa2e4a5491d9
tags: ["Python imports", "evals compaction module", "JevCompactor", "search"]
timestamp: 2026-10-10T15:02:19.577367+00:00
source: agentmemory
session_id: 20261010_095645_2ba18c
importance: 4
confidence: 1
---
# Summary

A file content search for evals.compaction references found 8 matches in 4 Python files under /Users/davec/.hermes/hermes-agent. The matches show consistent usage of evals.compaction.fixtures, evals.compaction.jev_arm, and evals.compaction.policies modules across scripts, runner, and tests, indicating the compaction package is actively imported for token estimation, transcript loading, Jev compaction logic, and policy application.

## Facts
- Total count: 8 matches across 4 files
- jev_cycles.py lines 16-17: imports estimate_tokens, load_transcript from evals.compaction.fixtures and JevCompactor, JevOptions, collect_tool_calls from evals.compaction.jev_arm
- codex_arm.py line 42: imports load_transcript from evals.compaction.fixtures
- runner.py lines 30, 35, 299: imports from evals.compaction.fixtures, evals.compaction.policies (EVAL_MODEL, POLICIES, apply_policy), and evals.compaction.jev_arm (JevCompactor, JevOptions)
- test_compaction_jev_arm.py lines 9-10: imports synthetic_transcript, total_tokens from evals.compaction.fixtures and JevCompactor, JevOptions, fake_asker, message_text from evals.compaction.jev_arm

## Concepts
- Python imports
- evals compaction module
- JevCompactor

## Files
- `/Users/davec/.hermes/hermes-agent/evals/compaction/scripts/jev_cycles.py`
- `/Users/davec/.hermes/hermes-agent/evals/compaction/scripts/codex_arm.py`
- `/Users/davec/.hermes/hermes-agent/evals/compaction/runner.py`
- `/Users/davec/.hermes/hermes-agent/tests/evals/test_compaction_jev_arm.py`

_Importance: 4 · Confidence: 1_
