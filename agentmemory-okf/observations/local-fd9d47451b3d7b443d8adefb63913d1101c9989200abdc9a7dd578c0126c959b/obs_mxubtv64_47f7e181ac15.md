---
type: CommandRun
title: AgentMemory health check: sessions endpoint unreachable, livez OK
description: Terminal curl diagnostic against 10.1.2.1:3111 with Bearer auth from .env
resource: agentmemory://observation/obs_mxubtv64_47f7e181ac15
tags: ["API health check", "Bearer token authentication", "curl timeout", "HTTP status codes", "commandrun"]
timestamp: 2026-12-19T11:21:21.676793+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

A terminal command performed an AgentMemory API health check by reading a Bearer token from a local .env file, then curling the sessions endpoint (timed out after 60s, HTTP 000) and the livez endpoint (200 OK in ~3ms). The sessions service appears unreachable while the liveness probe responds normally.

## Facts
- Command extracted AGENTMEMORY_SECRET from /home/davec/.agentmemory/.env via grep/cut
- Sessions endpoint /agentmemory/sessions returned HTTP 000 after 60.002536s (connection timeout)
- Livez endpoint /agentmemory/livez returned HTTP 200 in 0.003149s
- Total command duration was 61093ms (~61s), exit code 0
- Tool call ID: call_72bf5671117aac9298d971c0

## Concepts
- API health check
- Bearer token authentication
- curl timeout
- HTTP status codes

## Files
- `/home/davec/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
