---
type: CommandRun
title: Inspect LaunchControl system logs
description: Running log show to debug LaunchControl errors
resource: agentmemory://observation/obs_mxoi93ro_733c53968ec0
tags: ["system logs", "LaunchServices", "LaunchControl", "macOS debugging", "commandrun"]
timestamp: 2026-12-15T09:34:33.300069+00:00
source: agentmemory
session_id: local-5fcce7e842c085b362ccc740446afedc5fa20442b2f2a3fb0c1b60c8f35e5868
importance: 4
confidence: 1
---
# Summary

The user executed a terminal command to retrieve filtered system logs for LaunchControl within a specific time window. The logs revealed a registration failure related to Apple's LaunchServices registration process.

## Facts
- Command used: log show with specific time range and grep filters for LaunchControl
- Error identified: Failed to get unit 51600 from com.apple.launchservices:registration
- Timestamp of error: 2026-12-15 03:32:51.278

## Concepts
- system logs
- LaunchServices
- LaunchControl
- macOS debugging

_Importance: 4 · Confidence: 1_
