---
type: Search
title: HERMES_DUMP_REQUESTS environment variable usage found
description: Searched *.py files for HERMES_DUMP_REQUESTS in hermes-agent
resource: agentmemory://observation/obs_muqiy837_7bb04ccacdd8
tags: ["environment variable gating", "API request debugging", "env_var_enabled", "_dump_api_request_debug", "search"]
timestamp: 2026-10-02T05:30:30.641032+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 3
confidence: 1
---
# Summary

A file search for HERMES_DUMP_REQUESTS located its usage in turn_api_request.py, where an environment variable check gates a preflight debug dump of API request kwargs via agent._dump_api_request_debug. This shows request dumping is opt-in via env var and occurs before the API call is sent.

## Facts
- Pattern "HERMES_DUMP_REQUESTS" found in /Users/davec/.hermes/hermes-agent/agent/turn_api_request.py
- Line 166: if env_var_enabled("HERMES_DUMP_REQUESTS"):
- Line 167: calls agent._dump_api_request_debug(api_kwargs, reason="preflight") when enabled
- Total search count: 9 matches across files

## Concepts
- environment variable gating
- API request debugging
- env_var_enabled
- _dump_api_request_debug

## Files
- `/Users/davec/.hermes/hermes-agent/agent/turn_api_request.py`

_Importance: 3 · Confidence: 1_
