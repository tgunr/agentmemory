---
type: CommandRun
title: Review compression rollback implementation
description: git show and diff for commit bd6d576eba38
resource: agentmemory://observation/obs_mv2m5ah3_51ba91be0dc8
tags: ["immutability", "context compression", "anti-growth guard", "rollback mechanism", "conversation_compression", "commandrun"]
timestamp: 2026-10-10T16:33:13.283210+00:00
source: agentmemory
session_id: 20261010_104956_448f3e
importance: 7
confidence: 1
---
# Summary

The user inspected a recent commit that implements a rollback mechanism for the compression engine. This ensures that if compression causes transcript growth or errors, the system reverts to the immutable input snapshot rather than committing a corrupted or oversized state.

## Facts
- Commit bd6d576eba38 fixes mutating engine failures in conversation compression.
- The fix restores the pre-compression transcript if the context engine raises an error.
- Memory publication is deferred until the candidate passes refusal gates.
- The function _salvage_or_refuse_grown_transcript now uses original_messages instead of mutated messages for size estimation and salvage attempts.

## Concepts
- immutability
- context compression
- anti-growth guard
- rollback mechanism
- conversation_compression

## Files
- `agent/conversation_compression.py`
- `tests/agent/test_compression_refusal_restores_transcript.py`

_Importance: 7 · Confidence: 1_
