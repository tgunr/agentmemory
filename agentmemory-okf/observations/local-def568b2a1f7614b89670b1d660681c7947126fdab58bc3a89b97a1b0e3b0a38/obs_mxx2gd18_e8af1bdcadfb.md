---
type: CommandRun
title: AgentMemory export API call timed out
description: Local curl to http://127.0.0.1:3111/agentmemory/export returned HTTP=000 after 120s
resource: agentmemory://observation/obs_mxx2gd18_e8af1bdcadfb
tags: ["HTTP API timeout", "Bearer token authentication", "AgentMemory export endpoint", "commandrun"]
timestamp: 2026-12-21T09:22:13.628595+00:00
source: agentmemory
session_id: local-def568b2a1f7614b89670b1d660681c7947126fdab58bc3a89b97a1b0e3b0a38
importance: 5
confidence: 1
---
# Summary

A shell command tried to fetch sessions from the local AgentMemory export endpoint using a Bearer token, but received HTTP=000 after the full 120-second curl timeout, suggesting the service at 127.0.0.1:3111 was unreachable or did not respond. The command completed with exit code 0 despite the failed HTTP request.

## Facts
- Tool: terminal; command attempted to export up to 5 sessions from AgentMemory API at localhost:3111
- Authentication used Bearer token from AGENTMEMORY_SECRET in ~/.agentmemory/.env
- Result: HTTP=000, elapsed=120s, indicating connection failure or curl timeout
- Command timeout was 150s; total tool duration was 120358ms (~120s)
- Exit code 0 with no tool error; response file /tmp/hermes-export-probe.json was empty or not created

## Concepts
- HTTP API timeout
- Bearer token authentication
- AgentMemory export endpoint

## Files
- `/tmp/hermes-export-probe.json`
- `~/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
