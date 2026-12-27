---
type: Search
title: Found _dump_api_request_debug call sites in Hermes agent
description: Searched *.py for dump_api_request_debug( under /Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_muqiy6gs_e2f8e2a467e1
tags: ["API request debugging", "Hermes agent", "environment variable gating", "search"]
timestamp: 2026-10-02T05:30:28.538063+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 4
confidence: 1
---
# Summary

A file search for dump_api_request_debug( across Python files in the Hermes agent repository returned a match in turn_api_request.py. The debug dump is invoked with reason="preflight" only when the HERMES_DUMP_REQUESTS environment variable is enabled, sitting within the pre-API-request hook flow. The full result set was truncated, indicating additional call sites exist elsewhere.

## Facts
- Pattern searched: dump_api_request_debug(
- Match found in agent/turn_api_request.py around lines 157-168
- Call: agent._dump_api_request_debug(api_kwargs, reason="preflight")
- Gated behind env_var_enabled("HERMES_DUMP_REQUESTS")
- Occurs inside _fire_pre_api_request_hook(...) context
- Total count 126, results truncated at 12 shown

## Concepts
- API request debugging
- Hermes agent
- environment variable gating

## Files
- `/Users/davec/.hermes/hermes-agent/agent/turn_api_request.py`

_Importance: 4 · Confidence: 1_
