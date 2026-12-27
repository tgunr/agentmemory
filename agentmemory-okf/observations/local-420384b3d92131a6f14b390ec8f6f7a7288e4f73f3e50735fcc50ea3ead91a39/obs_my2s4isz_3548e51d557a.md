---
type: CommandRun
title: Agent memory sessions export failed with JSON decode error
description: Terminal curl to localhost:3111 agentmemory export returned empty response
resource: agentmemory://observation/obs_my2s4isz_3548e51d557a
tags: ["API endpoint health check", "JSON parsing error", "bearer token authentication", "agent memory export", "commandrun"]
timestamp: 2026-12-25T09:19:42.131071+00:00
source: agentmemory
session_id: local-420384b3d92131a6f14b390ec8f6f7a7288e4f73f3e50735fcc50ea3ead91a39
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to export agent memory sessions from a local API using a bearer token from ~/.agentmemory/.env, but the curl response was empty or malformed. The downstream python3 JSON parser failed with JSONDecodeError because stdin contained no valid JSON. The command exited with code 1 after approximately two minutes.

## Facts
- Command read AGENTMEMORY_SECRET from ~/.agentmemory/.env and called http://127.0.0.1:3111/agentmemory/export?collections=sessions&maxSessions=1&offset=0 with Bearer authorization
- curl output was empty or invalid, causing python3 json.load to raise json.decoder.JSONDecodeError: Expecting value: line 1 column 1 (char 0)
- Command exited with code 1 after 120328ms; status error, is_error true
- Task ID: cron:9dfd463ca7d0:3e77c188115248fe991b5400580fdbf6; workdir /Users/davec

## Concepts
- API endpoint health check
- JSON parsing error
- bearer token authentication
- agent memory export

## Files
- `~/.agentmemory/.env`

_Importance: 4 · Confidence: 1_
