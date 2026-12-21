---
type: Search
title: Found JevCompactor references across 4 Python files
description: Search for jev_arm imports, JevCompactor, openrouter_asker, fit_state in /Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_mv2ivu06_c9fd22ca39bd
tags: ["jev_arm", "JevCompactor", "code search", "search"]
timestamp: 2026-10-10T15:01:53.187385+00:00
source: agentmemory
session_id: 20261010_095645_2ba18c
importance: 5
confidence: 1
---
# Summary

A code search for references to jev_arm, JevCompactor, openrouter_asker, and fit_state found 14 matches across 4 Python files in the hermes-agent evaluation directory. The core implementation lives in evals/compaction/jev_arm.py, which defines fit_state, openrouter_asker, and the JevCompactor class. Three consumer files import JevCompactor and JevOptions from this module for use in compaction cycle scripts, a runner, and unit tests.

## Facts
- Search matched 14 occurrences across 4 Python files
- Main definition file: /Users/davec/.hermes/hermes-agent/evals/compaction/jev_arm.py contains fit_state (line 222), openrouter_asker (line 424), JevCompactor class (line 448)
- Other files importing JevCompactor: evals/compaction/scripts/jev_cycles.py, evals/compaction/runner.py, tests/evals/test_compaction_jev_arm.py
- JevCompactor is instantiated with JevOptions and optionally a fake_asker for testing

## Concepts
- jev_arm
- JevCompactor
- code search

## Files
- `/Users/davec/.hermes/hermes-agent/evals/compaction/jev_arm.py`
- `/Users/davec/.hermes/hermes-agent/evals/compaction/scripts/jev_cycles.py`
- `/Users/davec/.hermes/hermes-agent/evals/compaction/runner.py`
- `/Users/davec/.hermes/hermes-agent/tests/evals/test_compaction_jev_arm.py`

_Importance: 5 · Confidence: 1_
