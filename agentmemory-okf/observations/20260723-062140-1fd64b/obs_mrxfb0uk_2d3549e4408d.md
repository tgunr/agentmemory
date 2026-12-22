---
type: CommandRun
title: Agent memory API returns unauthorized error
description: curl request to localhost:3111/agentmemory/actions failed with auth error
resource: agentmemory://observation/obs_mrxfb0uk_2d3549e4408d
tags: ["HTTP authentication", "Bearer token", "API authorization", "agent memory", "commandrun"]
timestamp: 2026-07-23T11:23:45.545598+00:00
source: agentmemory
session_id: 20260723_062140_1fd64b
importance: 5
confidence: 1
---
# Summary

A curl request to the local agent memory actions endpoint at http://localhost:3111/agentmemory/actions was made with a Bearer token from $AGENTMEMORY_SECRET, but the server responded with an "unauthorized" error, indicating authentication failure or insufficient permissions.

## Facts
- Command: curl -s -H "Authorization: Bearer $AGENTMEMORY_SECRET" "http://localhost:3111/agentmemory/actions" | jq .
- API response: {"error": "unauthorized"}
- Exit code: 0
- Timestamp: 2026-07-23T11:23:45.545598+00:00

## Concepts
- HTTP authentication
- Bearer token
- API authorization
- agent memory

_Importance: 5 · Confidence: 1_
