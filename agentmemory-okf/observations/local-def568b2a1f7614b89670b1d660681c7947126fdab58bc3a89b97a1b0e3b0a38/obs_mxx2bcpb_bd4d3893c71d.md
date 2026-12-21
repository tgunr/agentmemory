---
type: CommandRun
title: AgentMemory export curl via post_tool_call hook
description: Extracted AGENTMEMORY_SECRET and called localhost export endpoint
resource: agentmemory://observation/obs_mxx2bcpb_bd4d3893c71d
tags: ["AgentMemory API", "Bearer token auth", "cURL request", "localhost export endpoint", "shell environment variable extraction", "commandrun"]
timestamp: 2026-12-21T09:18:19.919236+00:00
source: agentmemory
session_id: local-def568b2a1f7614b89670b1d660681c7947126fdab58bc3a89b97a1b0e3b0a38
importance: 4
confidence: 1
---
# Summary

A post_tool_call hook executed a terminal command that extracted AGENTMEMORY_SECRET (64 characters) from ~/.agentmemory/.env and attempted to export sessions from the AgentMemory local API on port 3111. The request used a Bearer Authorization header and Accept: application/json. The curl likely hit its 25-second timeout (total duration 25329ms) and returned no visible body, though the terminal exited with code 0.

## Facts
- Command read AGENTMEMORY_SECRET from ~/.agentmemory/.env; secret_len=64
- curl targeted http://127.0.0.1:3111/agentmemory/export?collections=sessions&maxSessions=2&offset=0 with Bearer token auth
- Command duration was 25329ms, approaching the 25s curl -m timeout
- curl produced no visible response body; shell exit code was 0
- Hook: post_tool_call; task_id: cron:9dfd463ca7d0:f7aa87c37d14493da97a31b2f1c71f6c

## Concepts
- AgentMemory API
- Bearer token auth
- cURL request
- localhost export endpoint
- shell environment variable extraction

## Files
- `~/.agentmemory/.env`

_Importance: 4 · Confidence: 1_
