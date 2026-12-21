---
type: Search
title: Found fast-jev-compaction eval arm implementation
description: Search for fast-jev-related patterns across Python files in hermes-agent
resource: agentmemory://observation/obs_mv2ix8cq_a18832c14eed
tags: ["fast-jev-compaction", "compaction eval arm", "OpenRouter model integration", "search"]
timestamp: 2026-10-10T15:02:58.439286+00:00
source: agentmemory
session_id: 20261010_095645_2ba18c
importance: 5
confidence: 1
---
# Summary

A search across Python files located the fast-jev-compaction compaction eval arm and its tests. The core implementation is in evals/compaction/jev_arm.py, ported from tamaratran's GitHub repository, using the OpenRouter model "~typesafe/jev-latest". This establishes how compaction evaluation is integrated in the agent.

## Facts
- evals/compaction/jev_arm.py implements the fast-jev-compaction eval arm as a Python port of https://github.com/tamaratran/fast-jev-compaction (MIT)
- The model constant OPENROUTER_JEV_MODEL is set to "~typesafe/jev-latest" and only requires OPENROUTER_API_KEY
- Tests live in tests/evals/test_compaction_jev_arm.py, checking for "fast-jev-compaction truncated" in tool outputs
- evals/compaction/policies.py references fast-jev-compaction at line 48

## Concepts
- fast-jev-compaction
- compaction eval arm
- OpenRouter model integration

## Files
- `/Users/davec/.hermes/hermes-agent/evals/compaction/jev_arm.py`
- `/Users/davec/.hermes/hermes-agent/evals/compaction/policies.py`
- `/Users/davec/.hermes/hermes-agent/tests/evals/test_compaction_jev_arm.py`

_Importance: 5 · Confidence: 1_
