---
type: Error
title: Location Service Failure
description: mcp__iMCP__location_current tool execution error
resource: agentmemory://observation/obs_mu4vvtn4_7a0e77acfa24
tags: ["LocationServiceError", "geospatial data retrieval", "error"]
timestamp: 2026-09-17T02:01:37.740599+00:00
source: agentmemory
session_id: cron_579965e2d62f_20260916_210049
importance: 2
confidence: 1
---
# Summary

The attempt to retrieve the current location via the iMCP location tool failed due to a system-level LocationServiceError. This prevents the agent from accessing geospatial context for the current session.

## Facts
- Error Domain: LocationServiceError
- Error Code: 2
- Description: Failed to get location

## Concepts
- LocationServiceError
- geospatial data retrieval

_Importance: 2 · Confidence: 1_
