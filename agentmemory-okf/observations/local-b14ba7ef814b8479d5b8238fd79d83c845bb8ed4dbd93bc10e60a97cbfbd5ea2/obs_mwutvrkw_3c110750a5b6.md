---
type: CommandRun
title: Inspect agentmemory worker process file
description: Terminal command read ~/.iii/run/worker-84894-1.json and listed run directory
resource: agentmemory://observation/obs_mwutvrkw_3c110750a5b6
tags: ["worker process", "Node.js SDK", "WebSocket", "agent memory", "commandrun"]
timestamp: 2026-11-24T15:07:01.088001+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the worker process state file and listed the ~/.iii/run/ directory. The output shows an active Node.js SDK agentmemory worker (pid 84894) connected via WebSocket to ws://localhost:49134, started at timestamp 1795529718988. The run directory contains only this single worker file, confirming one active memory agent process.

## Facts
- Command: cat ~/.iii/run/worker-84894-1.json; echo "---"; ls ~/.iii/run/
- Worker JSON: pid 84894, url ws://localhost:49134, name agentmemory, sdk node, started_at 1795529718988
- Directory ~/.iii/run/ contains only worker-84894-1.json
- Exit code 0, no error, duration 16887 ms

## Concepts
- worker process
- Node.js SDK
- WebSocket
- agent memory

## Files
- `~/.iii/run/worker-84894-1.json`

_Importance: 5 · Confidence: 1_
