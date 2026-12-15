---
type: FileRead
title: Read WebUI error logs
description: Inspecting performance bottlenecks in the Hermes WebUI
resource: agentmemory://observation/obs_msfzd3py_968b0fc16ee0
tags: ["latency bottleneck", "cache lookup performance", "out-of-band refresh", "API performance profiling", "fileread"]
timestamp: 2026-08-05T11:05:06.067764+00:00
source: agentmemory
session_id: 20260805_055554_5fae0e
importance: 5
confidence: 1
---
# Summary

The logs reveal significant latency issues in the WebUI, specifically regarding the provider-catalog rebuild and the /api/sessions endpoint. This indicates performance bottlenecks in session cache lookups and CLI session retrieval.

## Facts
- The provider-catalog rebuild is exceeding its 4.0s budget, triggering out-of-band refreshes.
- A GET request to /api/sessions took 21,109.2ms to complete.
- The stage 'get_cli_sessions' accounted for 3,117.4ms of the request time.
- The stage 'session_list_cache_lookup' accounted for 1,392.1ms.

## Concepts
- latency bottleneck
- cache lookup performance
- out-of-band refresh
- API performance profiling

## Files
- `/Users/davec/.hermes/logs/webui.error.log`
- `/Users/davec/hermes-webui/server.py`

_Importance: 5 · Confidence: 1_
