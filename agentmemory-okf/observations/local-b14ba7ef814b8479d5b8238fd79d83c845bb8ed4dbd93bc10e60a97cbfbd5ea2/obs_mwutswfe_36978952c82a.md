---
type: CommandRun
title: Fetched agentmemory replay sessions via localhost API
description: Terminal command authenticated with AGENTMEMORY_SECRET from ~/.agentmemory/.env
resource: agentmemory://observation/obs_mwutswfe_36978952c82a
tags: ["agentmemory replay sessions API", "Bearer token authentication", "terminal curl command", "commandrun"]
timestamp: 2026-11-24T15:04:47.402827+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 4
confidence: 1
---
# Summary

A terminal command retrieved the list of agentmemory replay sessions from a local API running on port 3111. Authentication used a Bearer token loaded from ~/.agentmemory/.env. Four active sessions were returned, all associated with the /Users/davec/.hermes project, indicating recent agentmemory activity in that directory.

## Facts
- GET http://localhost:3111/agentmemory/replay/sessions with Bearer token from ~/.agentmemory/.env AGENTMEMORY_SECRET
- Response returned 4 active sessions, all under cwd/project /Users/davec/.hermes
- Session IDs: local-5155854777fde5f5566f8dff84e9cbd092bf6a4285b937f45ef7603de7c52b1e (5 obs), local-bdd9a3423eb8d2b750f6dc53d76916415a2e4da2cf0d033f1ab74ef74ac52fad (2 obs), local-09d27c47d57cd6f403f5442e37959dad290f64bb3b42858ec91279078e371731 (15 obs), local-1ac3a257f2001a5841856bf510bbc4117960fb57ebe3302769932e9d4577c51e (14 obs)
- Command completed successfully: exit_code 0, status ok, duration 17261ms, no error

## Concepts
- agentmemory replay sessions API
- Bearer token authentication
- terminal curl command

## Files
- `~/.agentmemory/.env`

_Importance: 4 · Confidence: 1_
