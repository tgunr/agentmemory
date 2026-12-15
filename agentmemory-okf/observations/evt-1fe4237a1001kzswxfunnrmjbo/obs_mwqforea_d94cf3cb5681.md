---
type: Error
title: SessionEnd Hook Error
description: System reported an unknown session error during hook execution
resource: agentmemory://observation/obs_mwqforea_d94cf3cb5681
tags: ["lifecycle hooks", "session management", "error handling", "error"]
timestamp: 2026-11-21T13:18:34.914Z
source: agentmemory
session_id: evt_1fe4237a1001KZSWXFunNRmJBo
importance: 5
confidence: 0.9
---
# Summary

The SessionEnd hook triggered a session_error with an unspecific "Unknown error" message. This indicates a failure in the session termination sequence that needs investigation to identify the root cause.

## Facts
- Error occurred during the SessionEnd hook lifecycle
- Error payload: {"error": "Unknown error", "type": "session_error"}

## Concepts
- lifecycle hooks
- session management
- error handling

_Importance: 5 · Confidence: 0.9_
