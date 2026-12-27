---
type: CommandRun
title: Searched codebase for overloaded and auto-recovery references
description: grep across agent failover/turn_recovery/conversation_loop files in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mxudkr11_a072c0155a96
tags: ["failover overload detection", "bounded auto-recovery ladder", "turn recovery", "commandrun"]
timestamp: 2026-12-19T12:10:15.637999+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 5
confidence: 1
---
# Summary

A terminal grep searched for overloaded and auto-recovery patterns across agent Python files, revealing the failover overload handling in turn_recovery.py and the bounded auto-recovery ladder in turn_recovery_autorecover.py plus configuration in agent_init.py. This maps out how the system classifies provider overload and executes bounded recovery after retries and fallbacks are exhausted.

## Facts
- Command ran in ~/.hermes/hermes-agent with exit code 0 and no error
- agent/turn_recovery.py references FailoverReason.overloaded at lines 1009, 1653; provider overload message at 1468, 1618; Z.AI overload 429 classification note at 1891
- agent/agent_init.py configures _auto_recovery_cycles (default 5) at lines 1251-1256
- agent/turn_api_error.py line 441 mentions bounded auto-recovery after fallback chain is spent
- agent/turn_recovery_autorecover.py implements bounded post-exhaustion auto-recovery ladder (#85426, #107307), cycles default 5, gated by TRANSIENT_REASONS

## Concepts
- failover overload detection
- bounded auto-recovery ladder
- turn recovery

## Files
- `agent/turn_recovery.py`
- `agent/agent_init.py`
- `agent/turn_api_error.py`
- `agent/turn_recovery_autorecover.py`

_Importance: 5 · Confidence: 1_
