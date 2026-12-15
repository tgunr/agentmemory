---
type: Error
title: Location Service Failure
description: mcp__iMCP__location_current tool call failed
resource: agentmemory://observation/obs_mtu3xsl6_48dbce00cf0a
tags: ["LocationServiceError", "geolocation", "error"]
timestamp: 2026-09-09T13:01:38.676898+00:00
source: agentmemory
session_id: cron_a9b330e497a5_20260909_080043
importance: 3
confidence: 0.9
---
# Summary

The attempt to retrieve the current location via the iMCP tool failed due to a LocationServiceError. This prevents the agent from accessing any location-based context or geolocation data.

## Facts
- Error Domain=LocationServiceError
- Code=2: Failed to get location

## Concepts
- LocationServiceError
- geolocation

_Importance: 3 · Confidence: 0.9_
