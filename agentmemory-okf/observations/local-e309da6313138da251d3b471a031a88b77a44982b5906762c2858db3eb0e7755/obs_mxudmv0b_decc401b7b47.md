---
type: CommandRun
title: Inspect fallback activation logic in turn_api_error.py
description: Terminal grep/sed inspected agent/turn_api_error.py lines 380-470 for failover handling
resource: agentmemory://observation/obs_mxudmv0b_decc401b7b47
tags: ["API error fallback logic", "failover chain", "retry handling", "rate-limit cooldown", "Python", "commandrun"]
timestamp: 2026-12-19T12:11:54.107509+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 5
confidence: 1
---
# Summary

The agent inspected the API error handling in agent/turn_api_error.py to understand when provider failover activates and how the terminal result is produced. The grep found no local definition of _try_activate_fallback in agent/*.py, so the function is likely defined elsewhere or inherited. This is relevant to debugging fallback and retry behavior in the Hermes agent.

## Facts
- grep for 'def _try_activate_fallback' in agent/*.py returned no matches before the separator line.
- sed output covered agent/turn_api_error.py lines 380-470, showing failover decision logic around _try_activate_fallback.
- Fallback activation is gated by _hook_declines_fallback and classified.should_fallback, _unclassified_local, shrink_spent, or reasoning_spent.
- A successful _try_activate_fallback call calls _arm_fallback_restart, resets retry_count and compression_attempts to 0, and returns _verdict('break').
- Terminal non-retryable path calls settle_delivered_partial then _verdict('return', nonretryable_client_error_result(...)) with provider, status, messages, and token context.
- For rate-limited attended sessions, free_tier_cooldown_ends_turn ends retries early by setting retry_count to max_retries when retry_count is below max_retries.
- Transient transport errors may defer rebuilding the primary client until a pending fallback chain resolves or fallback is needed.

## Concepts
- API error fallback logic
- failover chain
- retry handling
- rate-limit cooldown
- Python

## Files
- `~/.hermes/hermes-agent/agent/turn_api_error.py`

_Importance: 5 · Confidence: 1_
