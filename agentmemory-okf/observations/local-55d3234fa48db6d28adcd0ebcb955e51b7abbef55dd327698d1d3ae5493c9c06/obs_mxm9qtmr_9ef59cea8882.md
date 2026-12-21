---
type: Error
title: session_search failed: session_id not found in profile
description: Search for "DMARC record created" scoped to a nonexistent session
resource: agentmemory://observation/obs_mxm9qtmr_9ef59cea8882
tags: ["session_search", "profile scoping", "tool error", "DMARC record", "error"]
timestamp: 2026-12-13T20:00:51.075202+00:00
source: agentmemory
session_id: local-55d3234fa48db6d28adcd0ebcb955e51b7abbef55dd327698d1d3ae5493c9c06
importance: 2
confidence: 1
---
# Summary

The session_search tool was invoked to find a prior session mentioning "DMARC record created", but the specified session_id does not exist in the current profile. The search returned an error and no results; retrying requires supplying the correct profile or using the @session:<profile>/<id> link form. This matters because the session lookup for the DMARC record was blocked by profile scoping.

## Facts
- Tool: session_search, status: error, is_error: true, duration_ms: 5
- Query: "DMARC record created" with session_id "20261021_072819_f04629"
- Error: session_id not found in this profile: 20261021_072819_f04629
- Resolution suggested: pass profile=<name> if the session belongs to another profile, or use the @session:<profile>/<id> link
- tool_call_id: call_01a270fe638a7440a210cc45; task_id: local-55d3234fa48db6d28adcd0ebcb955e51b7abbef55dd327698d1d3ae5493c9c06

## Concepts
- session_search
- profile scoping
- tool error
- DMARC record

_Importance: 2 · Confidence: 1_
