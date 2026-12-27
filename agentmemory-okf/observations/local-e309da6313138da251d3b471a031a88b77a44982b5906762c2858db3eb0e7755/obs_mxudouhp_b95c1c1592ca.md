---
type: FileRead
title: Read turn_recovery_autorecover.py auto-recovery ladder
description: Read file /home/davec/.hermes/hermes-agent/agent/turn_recovery_autorecover.py
resource: agentmemory://observation/obs_mxudouhp_b95c1c1592ca
tags: ["turn recovery auto-recovery ladder", "jittered backoff", "transient error classification", "provider Retry-After", "fileread"]
timestamp: 2026-12-19T12:13:26.749125+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 3
confidence: 1
---
# Summary

Read the turn recovery auto-recovery ladder module that parks a turn with a visible countdown when the provider is temporarily unavailable after max_retries is exhausted, then re-enters the ordinary retry loop. The ladder uses a jittered 15/30/60/60/60 second schedule over up to 5 cycles, respects provider Retry-After up to 120 seconds, and only applies to transient transport errors when no answer text has reached the user yet.

## Facts
- File path: /home/davec/.hermes/hermes-agent/agent/turn_recovery_autorecover.py
- Implements bounded post-exhaustion auto-recovery ladder for pre-delivery turns
- Default cycles: 5, jittered schedule 15/30/60/60/60 seconds
- Provider Retry-After honored up to 120 seconds cap
- Only engages for transient reasons (5xx, overload/529, connect/read timeouts) and no answer text streamed yet
- Non-retryable classes (auth, format, content policy, billing, entitlement) never enter the ladder
- Interrupt cancels the wait cleanly
- Function auto_recovery_cycles() reads agent._auto_recovery_cycles (0 disables)
- Function ladder_wait_seconds() computes jittered backoff or Retry-After
- Function ladder_eligible() checks cycles configured, transient verdict, and no content after think block

## Concepts
- turn recovery auto-recovery ladder
- jittered backoff
- transient error classification
- provider Retry-After

## Files
- `/home/davec/.hermes/hermes-agent/agent/turn_recovery_autorecover.py`

_Importance: 3 · Confidence: 1_
