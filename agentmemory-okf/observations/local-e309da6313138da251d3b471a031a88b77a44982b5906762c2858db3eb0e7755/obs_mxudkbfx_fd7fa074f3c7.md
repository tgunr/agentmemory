---
type: FileRead
title: Inspect turn_recovery.py fallback and rate-limit handling logic
description: Lines 1880-1935 of agent/turn_recovery.py in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mxudkbfx_fd7fa074f3c7
tags: ["failover", "rate limiting", "transport failure retry", "credential pool recovery", "output token cap", "fileread"]
timestamp: 2026-12-19T12:09:55.437867+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 5
confidence: 1
---
# Summary

Read a section of turn_recovery.py showing the retry/fallback decision logic. It gates eager fallback on rate-limit vs transport-failure conditions, handles relay-wrapped output-cap errors, Z.AI overload backoff, credential-pool recoverability, auth failover, and Nous Portal shared rate-limit recording.

## Facts
- File inspected: ~/.hermes/hermes-agent/agent/turn_recovery.py (lines 1880-1935)
- _wrapped_output_cap_budget is parsed from error only when classified.reason == FailoverReason.rate_limit
- _is_transport_failure checks if classified.reason is in _TRANSPORT_FAILURE_REASONS
- Z.AI coding overload 429s detected via is_zai_coding_overload_error; raises max_retries to zai_coding_overload_retry_ceiling()
- _should_fallback is true when (is_rate_limited and no wrapped output cap budget) OR (transport failure and retry_count >= 2), excluding usage_window and hook_declines_fallback contexts
- Eager fallback checks credential pool recoverability; upstream rate limits bypass pool recovery; otherwise tries agent._try_activate_fallback
- Auth failures (401/403) with should_fallback set auth_failover_attempted and attempt one fallback activation
- Nous Portal genuine account-level 429s are recorded to a shared file for cross-session backoff

## Concepts
- failover
- rate limiting
- transport failure retry
- credential pool recovery
- output token cap

## Files
- `~/.hermes/hermes-agent/agent/turn_recovery.py`

_Importance: 5 · Confidence: 1_
