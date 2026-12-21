---
type: Error
title: Browser state request refused for unrecognized process
description: cua_browser_state for PID 55563 and window 1310 returned a refusal
resource: agentmemory://observation/obs_mt31rsna_d0267273da88
tags: ["computer_use", "browser state", "browser_route_unavailable", "native fallback", "error"]
timestamp: 2026-08-21T14:31:12.834985+00:00
source: agentmemory
session_id: 20260821_082405_638042
importance: 2
confidence: 1
---
# Summary

A computer-use browser state query was refused because PID 55563 was not recognized as a browser process. This blocks direct browser state retrieval through that route, but native fallback is available.

## Facts
- Tool was computer_use with action cua_browser_state
- Request used pid 55563 and window_id 1310
- Response status was refused with ok false
- Refusal code was browser_route_unavailable
- Message stated pid 55563 is not a recognized browser process
- native_fallback_available was true

## Concepts
- computer_use
- browser state
- browser_route_unavailable
- native fallback

_Importance: 2 · Confidence: 1_
