---
type: CommandRun
title: Investigate AgentMemory files and OKF bridge
description: Debugging export failures and checking data directory contents
resource: agentmemory://observation/obs_mxomirz2_5227ca269ab7
tags: ["REST API error 405", "binary data storage", "agent memory export", "launchctl service management", "commandrun"]
timestamp: 2026-12-15T11:34:03.038902+00:00
source: agentmemory
session_id: local-10904522578afd83c51336b57455aa15f699cc2033353e646e4d6991109be198
importance: 6
confidence: 1
---
# Summary

The user attempted to inspect the local AgentMemory binary data files and the OKF bridge implementation. The investigation revealed that the expected data files are missing from the home directory and historical logs indicate recurring HTTP 405 errors from the local REST service, suggesting the service is misconfigured or unresponsive.

## Facts
- The command failed to find files in ~/data/agentmemory/data/ (FileNotFoundError for mem%3Asessions.bin).
- okf-bridge.py uses export.get() for keys: graphNodes, memories, observations, sessions, exportedAt, and version.
- Historical logs show a past EXPORT_FAILED due to HTTP 405 on http://127.0.0.1:3111/agentmemory/export.
- HTTP 405 error suggests the AgentMemory REST service might be down or rejecting the request method.

## Concepts
- REST API error 405
- binary data storage
- agent memory export
- launchctl service management

## Files
- `/Volumes/AI/agentmemory-hooks/okf-bridge.py`
- `~/data/agentmemory/data/mem%3Asessions.bin`

_Importance: 6 · Confidence: 1_
