---
type: Error
title: Location service failure
description: mcp__iMCP__location_current tool call failed
resource: agentmemory://observation/obs_mt6ld5py_58daf8f969e1
tags: ["LocationServiceError", "location services", "error"]
timestamp: 2026-08-24T02:03:00.787221+00:00
source: agentmemory
session_id: cron_579965e2d62f_20260823_210001
importance: 2
confidence: 0.9
---
# Summary

The attempt to retrieve the current location via the mcp__iMCP__location_current tool failed with a system-level error. This prevents the agent from determining the user's geographic context.

## Facts
- LocationServiceError Code=2
- Error message: Failed to get location

## Concepts
- LocationServiceError
- location services

_Importance: 2 · Confidence: 0.9_
