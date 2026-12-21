---
type: CommandRun
title: AgentMemory compression API returned missing session/project error
description: Local curl request to /agentmemory/compression lacked required sessionId or project parameter
resource: agentmemory://observation/obs_mwutqkcc_bbfc6e88c7c9
tags: ["AgentMemory API", "HTTP 400", "sessionId/project parameter requirement", "commandrun"]
timestamp: 2026-11-24T15:02:58.428701+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 3
confidence: 1
---
# Summary

A terminal command queried the local AgentMemory compression endpoint to inspect its response. The request failed validation because neither sessionId nor project was supplied, indicating the API requires one of those parameters.

## Facts
- Command fetched a bearer token from ~/.agentmemory/.env (AGENTMEMORY_SECRET) and sent it to http://localhost:3111/agentmemory/compression.
- HTTP response was 400 after about 0.0022 seconds with body {"error":"Specify sessionId or project"}.
- The shell pipeline exited with code 0 because the curl output was piped to head and then echo, so the HTTP error was not propagated.

## Concepts
- AgentMemory API
- HTTP 400
- sessionId/project parameter requirement

## Files
- `~/.agentmemory/.env`

_Importance: 3 · Confidence: 1_
