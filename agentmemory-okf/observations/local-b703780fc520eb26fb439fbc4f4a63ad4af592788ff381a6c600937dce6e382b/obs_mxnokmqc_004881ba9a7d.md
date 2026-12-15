---
type: Error
title: Automation Update Failed: Invalid quiet_hours format
description: Tool execution error during preference updates
resource: agentmemory://observation/obs_mxnokmqc_004881ba9a7d
tags: ["data validation", "HH:MM format", "preference management", "error"]
timestamp: 2026-12-14T19:43:42.612528+00:00
source: agentmemory
session_id: local-b703780fc520eb26fb439fbc4f4a63ad4af592788ff381a6c600937dce6e382b
importance: 4
confidence: 1
---
# Summary

An attempt to update user preferences via the automations tool failed because the quiet_hours validation requires a specific HH:MM format. This error prevents the update of the timezone since the payload included an invalid or null quiet_hours field.

## Facts
- The tool 'pa' failed with a ValueError
- Error message: 'quiet_hours start and end must be HH:MM'
- The attempted update set 'quiet_hours' to null and 'timezone' to 'America/Chicago'

## Concepts
- data validation
- HH:MM format
- preference management

_Importance: 4 · Confidence: 1_
