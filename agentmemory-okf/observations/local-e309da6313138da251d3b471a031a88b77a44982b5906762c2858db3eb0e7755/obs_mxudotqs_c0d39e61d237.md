---
type: Search
title: Locate _try_activate_fallback call sites in Hermes agent runtime
description: Grep of ~/.hermes/hermes-agent Python sources (excluding tests) plus definition context, triggered to trace fallback activation logic
resource: agentmemory://observation/obs_mxudotqs_c0d39e61d237
tags: ["fallback activation / failover routing", "API error classification (FailoverReason.reasoning_mandatory)", "agent runtime recovery and retry state tracking", "Python grep-based source navigation", "search"]
timestamp: 2026-12-19T12:13:25.780549+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 4
confidence: 1
---
# Summary

An agent was tracing how fallback activation is invoked across the Hermes agent runtime after an API error or recovery event. The grep mapped seven call sites across turn handling, response checking, empty responses, and recovery modules, revealing that most calls are argument-free while error-classification paths pass a reason and reset_at. A companion test file documents the expected override behavior for reasoning-mandatory failover.

## Facts
- Call sites found in ./agent/turn_api_call.py:273, ./agent/turn_api_error.py:398 and :432, ./agent/turn_response_check.py:305 and :325, ./agent/turn_empty_response.py:388, ./agent/turn_recovery.py:1719 and :1912
- ./agent/turn_api_error.py:398 and :432 pass reason=classified.reason and reset_at=reset_at to _try_activate_fallback
- ./agent/turn_api_call.py:273, ./agent/turn_response_check.py:305/325, and ./agent/turn_empty_response.py:388 call _try_activate_fallback() with no arguments
- ./agent/turn_recovery.py:1719 checks if not agent._try_activate_fallback(reason=classified.reason); :1912 passes reason and reset_at
- ./agent/agent_runtime_helpers.py:1907 contains a variant that mirrors _try_activate_fallback() but also updates _primary_runtime; :951 notes resetting the index even when activation fails so a failed fallback cannot strand the runtime
- Test mock in ./tests/agent/test_reasoning_disable_recovery.py overrides _try_activate_fallback(**kwargs) to append to self.activated and return True, and supplies _summarize_api_error; used with classify_api_error, FailoverReason.reasoning_mandatory, route_visit(agent), settle_unrecovered_error
- Test retry object uses SimpleNamespace with fields reasoning_mandatory_retry_visit, image_shrink_retry_attempted, provider_stale_refresh_attempted, primary_recovery_attempted, restart_with_redirected_messages
- Command ran from ~/.hermes/hermes-agent with grep -rn and -A60 context, head-limited output; duration 5655 ms, status ok, no error

## Concepts
- fallback activation / failover routing
- API error classification (FailoverReason.reasoning_mandatory)
- agent runtime recovery and retry state tracking
- Python grep-based source navigation

## Files
- `agent/turn_api_call.py`
- `agent/turn_api_error.py`
- `agent/turn_response_check.py`
- `agent/turn_empty_response.py`
- `agent/agent_runtime_helpers.py`
- `agent/turn_recovery.py`
- `tests/agent/test_reasoning_disable_recovery.py`

_Importance: 4 · Confidence: 1_
