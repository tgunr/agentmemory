---
type: Search
title: Search for 'Jev' pattern in Python files
description: Locating Jev compaction logic and implementation details
resource: agentmemory://observation/obs_mv2iqgzy_c90e6d61ce8e
tags: ["memory compaction", "tool call scoring", "JevCompactor", "token limits", "search"]
timestamp: 2026-10-10T14:57:43.049162+00:00
source: agentmemory
session_id: 20261010_095645_2ba18c
importance: 5
confidence: 1
---
# Summary

Searched for 'Jev' across the codebase to understand its role in memory compaction. Identified key files involving Jev scores, compaction cycles, and the JevCompactor implementation used for managing session history.

## Facts
- Found 'Jev' references in evals/compaction/ directory
- Jev is used for scoring tool calls/results for compaction
- JevCompactor and JevOptions classes implement the compaction logic
- Jev has a token limit (max_state_tokens) and fallback mechanism

## Concepts
- memory compaction
- tool call scoring
- JevCompactor
- token limits

## Files
- `/Users/davec/.hermes/hermes-agent/evals/compaction/policies.py`
- `/Users/davec/.hermes/hermes-agent/evals/compaction/scripts/jev_cycles.py`
- `/Users/davec/.hermes/hermes-agent/evals/compaction/jev_arm.py`

_Importance: 5 · Confidence: 1_
