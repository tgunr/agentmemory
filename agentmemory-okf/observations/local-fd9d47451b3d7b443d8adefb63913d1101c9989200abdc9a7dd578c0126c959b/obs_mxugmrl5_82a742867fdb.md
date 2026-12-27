---
type: CommandRun
title: AgentMemory worker logs show registration and state::list warning
description: Post-tool output from log inspection command
resource: agentmemory://observation/obs_mxugmrl5_82a742867fdb
tags: ["agentmemory", "worker registration", "state::list not found", "Bearer authentication", "context generation", "commandrun"]
timestamp: 2026-12-19T13:35:48.521064+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

A terminal command read the most recent agentmemory log file and filtered lines from worker registration onward. The output confirms the worker registered successfully but emitted a warning that state::list is not found in namespace agentmemory-3111. Multiple context generation events and the viewer binding on port 3113 with Bearer authentication were also observed.

## Facts
- Worker registered with ID: 0f456369-c7af-4424-9a89-8da0e123b638
- Warning: state::list function not found in namespace agentmemory-3111 while waiting for state worker to register state::get and state::list
- Context generated events recorded: 2 blocks, 1892 tokens (repeated)
- Viewer URL: http://localhost:3113 bound to 0.0.0.0, inbound Bearer required
- Allowed Host headers: 10.1.2.1:3113, 192.168.88.2:3113, pve.local:3113, localhost:3113, 127.0.0.1:3113
- Command exit code: 0, no error

## Concepts
- agentmemory
- worker registration
- state::list not found
- Bearer authentication
- context generation

## Files
- `/home/davec/data/agentmemory/compose-state/*/agentmemory-3111/logs/agentmemory.log`

_Importance: 5 · Confidence: 1_
