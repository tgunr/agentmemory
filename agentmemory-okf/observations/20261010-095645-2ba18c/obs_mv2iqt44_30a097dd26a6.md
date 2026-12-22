---
type: Search
title: Found JevCompactor usage across evals/compaction module
description: Searched *.py for jev_arm/JevCompactor/from evals.compaction patterns
resource: agentmemory://observation/obs_mv2iqt44_30a097dd26a6
tags: ["JevCompactor", "evals/compaction", "fast-jev-compaction", "評価/圧縮モジュール", "search"]
timestamp: 2026-10-10T14:57:58.753043+00:00
source: agentmemory
session_id: 20261010_095645_2ba18c
importance: 5
confidence: 1
---
# Summary

A file search across the hermes-agent codebase located the JevCompactor class definition and all its call sites. This establishes jev_arm.py as the core module for the fast-jev-compaction eval arm, with consumers in the runner, cycles script, and a dedicated test suite.

## Facts
- 16 total matches found across multiple files
- JevCompactor class defined at evals/compaction/jev_arm.py line 448
- JevCompactor imported/used in evals/compaction/scripts/jev_cycles.py (line 17), evals/compaction/runner.py (line 299), and tests/evals/test_compaction_jev_arm.py (line 10)
- evals/compaction/policies.py references jev_arm.py in a comment about fast-jev-compaction
- Test file exists at tests/evals/test_compaction_jev_arm.py with JevCompactor instantiation examples

## Concepts
- JevCompactor
- evals/compaction
- fast-jev-compaction
- 評価/圧縮モジュール

## Files
- `/Users/davec/.hermes/hermes-agent/evals/compaction/jev_arm.py`
- `/Users/davec/.hermes/hermes-agent/evals/compaction/scripts/jev_cycles.py`
- `/Users/davec/.hermes/hermes-agent/evals/compaction/runner.py`
- `/Users/davec/.hermes/hermes-agent/evals/compaction/policies.py`
- `/Users/davec/.hermes/hermes-agent/tests/evals/test_compaction_jev_arm.py`

_Importance: 5 · Confidence: 1_
