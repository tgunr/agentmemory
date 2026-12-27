---
type: FileRead
title: Read api.ts trigger definitions for sessions and observations endpoints
description: Lines 855-914 of /Volumes/AI/agentmemory/src/triggers/api.ts (file has 3234 total lines)
resource: agentmemory://observation/obs_mrtm4ki7_1ce80a791267
tags: ["HTTP trigger registration", "agent ID filtering with wildcard support", "KV store queries", "session and observation API endpoints", "fileread"]
timestamp: 2026-07-20T19:23:37.035461+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 3
confidence: 1
---
# Summary

Read a portion of the API trigger registration file showing two GET endpoints for listing sessions and observations. Both implement identical agent scoping logic with wildcard support, and the sessions endpoint additionally enriches results with KV-stored summaries. This establishes the pattern for agent-scoped data access in the agentmemory API layer.

## Facts
- Two HTTP triggers registered: api::sessions (GET /agentmemory/sessions) and api::observations (GET /agentmemory/observations)
- Both endpoints support agent ID filtering with wildcard "*" meaning no filter, explicit agent ID, or fallback to current agent via isAgentScopeIsolated()/getAgentId()
- Sessions endpoint fetches SessionSummary from KV store per session and merges into response body
- Observations endpoint requires sessionId query parameter (returns 400 if missing) and lists CompressedObservation from KV.observations(sessionId)
- File is 123487 bytes, 3234 lines total; this read was truncated with hint to continue at offset 915

## Concepts
- HTTP trigger registration
- agent ID filtering with wildcard support
- KV store queries
- session and observation API endpoints

## Files
- `/Volumes/AI/agentmemory/src/triggers/api.ts`

_Importance: 3 · Confidence: 1_
