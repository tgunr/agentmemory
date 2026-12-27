---
type: CommandRun
title: Exported AgentMemory session index to scratch JSON
description: Fetched the local AgentMemory session list with an authenticated HTTP request and parsed it.
resource: agentmemory://observation/obs_mxu8ootz_86a6c7ac5c92
tags: ["AgentMemory API", "session observation export", "authenticated curl request", "JSON parsing", "local cache file", "commandrun"]
timestamp: 2026-12-19T09:53:21.335531+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 4
confidence: 1
---
# Summary

The agent retrieved a large local AgentMemory session and observation index into a scratch cache to inventory the memory store. The dataset is substantial at 10660 sessions and 50934 observations, with no next cursor reported.

## Facts
- Command ran in /home/davec with a 150 second timeout and completed in 43385 ms with exit code 0.
- HTTP request to http://127.0.0.1:3111/agentmemory/sessions returned status 200, downloaded 11996627 bytes in 42.785291 seconds.
- Response JSON was saved to /home/davec/.hermes/cache/scratch/am_sess.json and includes a sessions array with nextCursor null.
- Parsed data contained 10660 sessions and 50934 total observations using observationCount.
- One visible session entry had cwd /Users/davec/.hermes/hermes-agent and endedAt starting 2026-07-20T15:0.
- The command used bearer authentication from a local environment variable and was auto-approved by an earlier always approval for script execution via -e/-c flags.

## Concepts
- AgentMemory API
- session observation export
- authenticated curl request
- JSON parsing
- local cache file

## Files
- `/home/davec/.hermes/cache/scratch/am_sess.json`

_Importance: 4 · Confidence: 1_
