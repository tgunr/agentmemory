---
type: FileRead
title: Read API trigger implementation
description: /src/triggers/api.ts
resource: agentmemory://observation/obs_mt8z9w9t_6cebd02466e6
tags: ["HTTP triggers", "API validation", "SDK registration", "Memory persistence", "fileread"]
timestamp: 2026-08-25T18:07:55.550233+00:00
source: agentmemory
session_id: 20260825_122540_dae1d0
importance: 5
confidence: 1
---
# Summary

The file contains the HTTP trigger implementations for the agent memory system. It defines how external API calls map to internal SDK functions like "mem::remember" and "api::forget".

## Facts
- Implements a POST endpoint at /agentmemory/remember
- Validates req.body.content (non-empty string) and req.body.project (non-empty string if provided)
- Triggers the "mem::remember" function via SDK
- Payload supports content, type, concepts, files, ttlDays, sourceObservationIds, and project
- Registering "api::forget" function which takes sessionId, observationIds, or memoryId

## Concepts
- HTTP triggers
- API validation
- SDK registration
- Memory persistence

## Files
- `/Users/davec/MCP_Local/agentmemory/src/triggers/api.ts`

_Importance: 5 · Confidence: 1_
