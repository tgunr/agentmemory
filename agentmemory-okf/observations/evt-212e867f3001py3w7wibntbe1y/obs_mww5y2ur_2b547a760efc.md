---
type: Observation
title: SessionEnd Hook Error
description: Unexpected error during SessionEnd lifecycle hook
resource: agentmemory://observation/obs_mww5y2ur_2b547a760efc
tags: ["lifecycle hooks", "session management", "error handling", "observation"]
timestamp: 2026-11-25T13:32:30.579Z
source: agentmemory
session_id: evt_212e867f3001py3W7wIBntbe1Y
importance: 4
confidence: 1
---
# Summary

A session termination event resulted in an unhandled or generic error. This indicates a failure in the cleanup or logging logic during the session end lifecycle.

## Facts
- The SessionEnd hook triggered an error.
- Error type is reported as "session_error".
- Error message is a generic "Unknown error".

## Concepts
- lifecycle hooks
- session management
- error handling

_Importance: 4 · Confidence: 1_
