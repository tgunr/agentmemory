---
type: Search
title: Found JevCompactor and OpenRouter integration across compaction modules
description: Searched *.py files in /Users/davec/.hermes/hermes-agent for OPENROUTER_DECISIONS_URL|openrouter_asker|JevCompactor
resource: agentmemory://observation/obs_mv2isy33_015fad28cc1f
tags: ["JevCompactor", "OpenRouter API", "compaction evaluation", "jev_arm", "search"]
timestamp: 2026-10-10T14:59:38.507899+00:00
source: agentmemory
session_id: 20261010_095645_2ba18c
importance: 5
confidence: 1
---
# Summary

A code search revealed that JevCompactor is a central class in the evals/compaction module, backed by an OpenRouter decisions API endpoint and an openrouter_asker function. It is referenced across the compaction evaluation scripts (jev_cycles.py, runner.py) and has dedicated test coverage in test_compaction_jev_arm.py.

## Facts
- 14 total matches found across 4 Python files
- OPENROUTER_DECISIONS_URL = "https://openrouter.ai/api/alpha/decisions" defined at jev_arm.py line 40
- openrouter_asker function defined at jev_arm.py line 424
- JevCompactor class defined at jev_arm.py line 448
- JevCompactor imported and instantiated in jev_cycles.py lines 17, 37
- JevCompactor imported and used in runner.py lines 299, 301
- Test file test_compaction_jev_arm.py imports JevCompactor, JevOptions, fake_asker, message_text

## Concepts
- JevCompactor
- OpenRouter API
- compaction evaluation
- jev_arm

## Files
- `/Users/davec/.hermes/hermes-agent/evals/compaction/jev_arm.py`
- `/Users/davec/.hermes/hermes-agent/evals/compaction/scripts/jev_cycles.py`
- `/Users/davec/.hermes/hermes-agent/evals/compaction/runner.py`
- `/Users/davec/.hermes/hermes-agent/tests/evals/test_compaction_jev_arm.py`

_Importance: 5 · Confidence: 1_
