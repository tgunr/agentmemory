---
type: FileRead
title: Read API Triggers Implementation
description: /src/triggers/api.ts
resource: agentmemory://observation/obs_mtg0kokg_a6eaa31f6710
tags: ["HTTP triggers", "KV storage", "API authentication", "agent filtering", "CompressedObservation", "fileread"]
timestamp: 2026-08-30T16:18:41.630222+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 4
confidence: 1
---
# Summary

The agent inspected the API trigger implementation to understand how sessions and observations are exposed via HTTP. This provides insight into the data schema for sessions, summaries, and compressed observations.

## Facts
- The file contains HTTP trigger registrations for the agent memory system.
- api::sessions endpoint retrieves session data and joins it with summaries from KV storage.
- api::observations endpoint retrieves compressed observations for a specific sessionId.
- Observation filtering supports wildcard agentId ("*") or explicit agentId via query parameters.
- api::file-context is a partially visible endpoint starting at line 984.

## Concepts
- HTTP triggers
- KV storage
- API authentication
- agent filtering
- CompressedObservation

## Files
- `/Users/davec/MCP_Local/agentmemory/src/triggers/api.ts`

_Importance: 4 · Confidence: 1_
