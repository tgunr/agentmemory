---
type: CommandRun
title: AgentMemory engine health and function metrics check
description: Read engine state and queried local health endpoint on port 3111
resource: agentmemory://observation/obs_mxud0rj8_afe2eea809db
tags: ["AgentMemory engine", "health endpoint", "function metrics", "mem::compress", "mem::summarize", "memory RSS usage", "commandrun"]
timestamp: 2026-12-19T11:54:43.172911+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

A terminal diagnostic read the AgentMemory engine state and queried the local health endpoint. The engine was healthy but its function metrics showed notably more failures than successes for both compression and summarization. This suggests a reliability issue worth investigating in the memory engine's background functions.

## Facts
- Engine state reported kind compose, namespace agentmemory-3111, restPort 3111, viewerPort 3113, enginePort 49134, and engineUrl ws://127.0.0.1:49134.
- Paths and processes: compose file /home/davec/data/agentmemory/compose/worker-compose.yaml, state dir /home/davec/data/agentmemory/compose-state, log /home/davec/.agentmemory/compose-3111.log with logStartOffset 70535, binary /home/davec/.agentmemory/bin/iii, composePid 3218017, enginePid 3218091.
- Worker versions were state 0.22.22 and http 0.22.8.
- Health check returned status healthy with rss 641019904.
- Function metrics: mem::compress had successCount 44357 and failureCount 68362; mem::summarize had successCount 10046 and failureCount 45142.
- The command used a bearer token loaded from a local .env file for authorization and was auto-approved after being flagged for script execution via -e/-c by an existing always approval.

## Concepts
- AgentMemory engine
- health endpoint
- function metrics
- mem::compress
- mem::summarize
- memory RSS usage

## Files
- `/home/davec/.agentmemory/engine-state.json`
- `/home/davec/data/agentmemory/compose/worker-compose.yaml`
- `/home/davec/.agentmemory/compose-3111.log`

_Importance: 5 · Confidence: 1_
