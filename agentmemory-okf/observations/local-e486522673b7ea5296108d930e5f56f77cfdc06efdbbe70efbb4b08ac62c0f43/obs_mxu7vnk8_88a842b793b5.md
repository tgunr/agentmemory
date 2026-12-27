---
type: CommandRun
title: AgentMemory API latency probe on localhost
description: Terminal test of health, remember, and search endpoints for project hermes-migration
resource: agentmemory://observation/obs_mxu7vnk8_88a842b793b5
tags: ["AgentMemory API", "latency probe", "HTTP health/remember/search endpoints", "Python urllib", "bearer token authentication", "localhost service", "commandrun"]
timestamp: 2026-12-19T09:30:46.664269+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 4
confidence: 1
---
# Summary

A local latency probe measured AgentMemory API health, write, and search responsiveness. All requests succeeded, with remember taking about 3.61s, which is useful for performance context in the hermes-migration work. The command was a heredoc script and required prior always-approval auto-approval.

## Facts
- Ran a terminal command from /home/davec using a Python heredoc to probe the local AgentMemory HTTP API at http://127.0.0.1:3111.
- Loaded a bearer token from ~/.agentmemory/.env for Authorization; the token value was not exposed in the output.
- GET /agentmemory/health returned HTTP 200 in 1.3313429355621338s and 4048 bytes.
- POST /agentmemory/remember with content 'latency probe 2026-12-19', title 'latency probe', concepts ['probe'], and project 'hermes-migration' returned HTTP 201 in 3.6149349212646484s and 453 bytes.
- POST /agentmemory/search with query 'latency probe' and limit 1 returned HTTP 200 in 1.6136431694030762s and 535 bytes.
- Overall tool duration was 9251 ms; exit code was 0 with no error, and the heredoc script was auto-approved by an earlier saved 'always' approval.

## Concepts
- AgentMemory API
- latency probe
- HTTP health/remember/search endpoints
- Python urllib
- bearer token authentication
- localhost service

## Files
- `~/.agentmemory/.env`

_Importance: 4 · Confidence: 1_
