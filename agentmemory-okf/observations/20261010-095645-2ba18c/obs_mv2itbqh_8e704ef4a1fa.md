---
type: Search
title: Search for JevCompactor and related compaction logic
description: Searching codebase for JevCompactor, fit_state, and token management
resource: agentmemory://observation/obs_mv2itbqh_8e704ef4a1fa
tags: ["context compaction", "token limit management", "JevCompactor", "jev_arm", "search"]
timestamp: 2026-10-10T14:59:56.198197+00:00
source: agentmemory
session_id: 20261010_095645_2ba18c
importance: 6
confidence: 1
---
# Summary

The search identified the core implementation of the Jev compaction system. It maps out the relationship between JevCompactor, JevOptions, and the utility functions like fit_state and openrouter_asker used for state management.

## Facts
- Found 17 matches across 5 files related to Jev compaction logic.
- JevCompactor is the primary class for managing message/tool call compaction.
- fit_state function is used to determine if history fits within max_state_tokens.
- Default max_state_tokens is set to 25,000 in jev_arm.py.
- openrouter_asker is used as a default asker within JevCompactor.

## Concepts
- context compaction
- token limit management
- JevCompactor
- jev_arm

## Files
- `/Users/davec/.hermes/hermes-agent/evals/compaction/scripts/jev_cycles.py`
- `/Users/davec/.hermes/hermes-agent/evals/compaction/jev_arm.py`
- `/Users/davec/.hermes/hermes-agent/evals/compaction/runner.py`
- `/Users/davec/.hermes/hermes-agent/tests/evals/test_compaction_jev_arm.py`

_Importance: 6 · Confidence: 1_
