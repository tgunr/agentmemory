---
type: CommandRun
title: Fetched AgentMemory observations via local API
description: Terminal curl request to /agentmemory/observations endpoint
resource: agentmemory://observation/obs_mxugnwnz_251ec24ddedf
tags: ["AgentMemory API", "Bearer authentication", "observation compression", "commandrun"]
timestamp: 2026-12-19T13:36:41.759298+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 4
confidence: 1
---
# Summary

A terminal command queried the local AgentMemory API to retrieve observations for a specific session. The curl request succeeded, returning observation records that show failed compression attempts and empty metadata fields.

## Facts
- Executed terminal command with curl to http://127.0.0.1:3111/agentmemory/observations?sessionId=local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b&limit=3
- Authentication used Bearer token read from /home/davec/.agentmemory/.env via AGENTMEMORY_SECRET
- Request completed successfully: exit_code 0, duration 174ms, status ok
- Returned 2 observations with compression status "failed" and empty concepts, facts, and files arrays
- Tool call ID: call_78c950219eb55c3436177fe2

## Concepts
- AgentMemory API
- Bearer authentication
- observation compression

## Files
- `/home/davec/.agentmemory/.env`

_Importance: 4 · Confidence: 1_
