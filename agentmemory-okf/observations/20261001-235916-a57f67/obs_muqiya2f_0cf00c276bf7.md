---
type: Search
title: Search found _dump_api_request_debug calls in turn_api_request.py
description: Searched for debug dump API request pattern in agent code
resource: agentmemory://observation/obs_muqiya2f_0cf00c276bf7
tags: ["search_files", "debug dump instrumentation", "HERMES_DUMP_REQUESTS environment variable", "preflight API request logging", "search"]
timestamp: 2026-10-02T05:30:33.205109+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 4
confidence: 1
---
# Summary

A file search for the debug API request dump pattern found 7 matches, with relevant code in turn_api_request.py around lines 166-167 where the HERMES_DUMP_REQUESTS environment variable triggers agent._dump_api_request_debug with reason="preflight" before sending the API request.

## Facts
- Pattern searched: _dump_api_request_debug|dump_api_request_debug
- Total matches found: 7 across files
- File searched: /Users/davec/.hermes/hermes-agent/agent/turn_api_request.py
- Match at line 166: env_var_enabled("HERMES_DUMP_REQUESTS") check
- Match at line 167: agent._dump_api_request_debug(api_kwargs, reason="preflight")

## Concepts
- search_files
- debug dump instrumentation
- HERMES_DUMP_REQUESTS environment variable
- preflight API request logging

## Files
- `/Users/davec/.hermes/hermes-agent/agent/turn_api_request.py`

_Importance: 4 · Confidence: 1_
