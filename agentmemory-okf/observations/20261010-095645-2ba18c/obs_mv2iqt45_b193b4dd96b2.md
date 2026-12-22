---
type: Search
title: Jev engine compaction config found across eval files
description: Searched *.py for Jev engine references in hermes-agent
resource: agentmemory://observation/obs_mv2iqt45_b193b4dd96b2
tags: ["memory compaction", "JevCompactor", "compaction engine selection", "search"]
timestamp: 2026-10-10T14:57:58.753449+00:00
source: agentmemory
session_id: 20261010_095645_2ba18c
importance: 5
confidence: 1
---
# Summary

A file search for Jev engine references found configuration and implementation spread across three eval compaction files. policies.json-style specs define several Jev engine variants with different memory retention thresholds and selection modes, while runner.py conditionally constructs JevCompactor when the engine field equals "jev". This reveals how the Jev compaction engine is parameterized and selected in the Hermes agent eval framework.

## Facts
- Search matched 16 occurrences across 3 files under /Users/davec/.hermes/hermes-agent/evals/compaction/
- policies.py defines multiple Jev engine specs with settings: preserve_recent_messages=40, keep_threshold=0.15, select=jev with result_budget_tokens=60000, select=recency with result_budget_tokens=60000
- jev_arm.py contains Jev compactor logic including opt.select == "jev" check at line 492
- runner.py instantiates JevCompactor(options=JevOptions(...)) when spec.get("engine") == "jev" at line 298-301

## Concepts
- memory compaction
- JevCompactor
- compaction engine selection

## Files
- `/Users/davec/.hermes/hermes-agent/evals/compaction/policies.py`
- `/Users/davec/.hermes/hermes-agent/evals/compaction/jev_arm.py`
- `/Users/davec/.hermes/hermes-agent/evals/compaction/runner.py`

_Importance: 5 · Confidence: 1_
