---
type: CommandRun
title: Manual compression retry via API
description: Triggering memory compression retry for a specific session
resource: agentmemory://observation/obs_mwuva828_da9d9aeab4d4
tags: ["memory compression", "api retry mechanism", "agent memory management", "commandrun"]
timestamp: 2026-11-24T15:46:15.248365+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 5
confidence: 1
---
# Summary

The agent manually triggered a memory compression retry using the local agentmemory API. This process successfully recovered a failed observation in the specified session, ensuring continuity in the memory stream.

## Facts
- Executed a curl POST request to http://localhost:3111/agentmemory/compression/retry
- Session ID: local-5155854777fde5f5566f8dff84e9cbd092bf6a4285b937f45ef7603de7c52b1e
- The retry successfully recovered 1 observation (obs_mwutn1nt_6411e70875aa) that had previously failed
- The operation completed with HTTP 200 in approximately 16.7 seconds

## Concepts
- memory compression
- api retry mechanism
- agent memory management

## Files
- `~/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
