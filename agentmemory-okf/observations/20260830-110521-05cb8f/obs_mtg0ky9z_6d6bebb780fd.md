---
type: discovery
title: List and Inspect AgentMemory Sessions
description: Querying the local agentmemory API to audit session history
resource: agentmemory://observation/obs_mtg0ky9z_6d6bebb780fd
tags: ["agentmemory API", "session management", "metadata inspection", "discovery"]
timestamp: 2026-08-30T16:18:54.213177+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 3
confidence: 1
---
# Summary

The agent queried the agentmemory service to understand the scale and structure of existing memory sessions. It successfully retrieved metadata for recent sessions, confirming the system has a large history of over 1700 entries.

## Facts
- Total sessions found: 1713
- Session schema includes: cwd, endedAt, id, observationCount, project, startedAt, status, summary, updatedAt
- Sessions are accessed via a local API at http://127.0.0.1:3111 using a bearer token from ~/.agentmemory/.env

## Concepts
- agentmemory API
- session management
- metadata inspection

## Files
- `~/.agentmemory/.env`

_Importance: 3 · Confidence: 1_
