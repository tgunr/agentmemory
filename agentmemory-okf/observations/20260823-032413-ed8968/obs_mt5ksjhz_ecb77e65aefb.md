---
type: file_write
title: Create nightly AgentMemory-to-OKF mirror script
description: Writes /Volumes/AI/agentmemory-hooks/mirror-okf.sh for Hermes cron sync
resource: agentmemory://observation/obs_mt5ksjhz_ecb77e65aefb
tags: ["AgentMemory export pagination", "OKF bundle submodule sync", "bash cron automation", "Bearer token auth", "failure exit codes", "file_write"]
timestamp: 2026-08-23T08:59:12.690359+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 6
confidence: 1
---
# Summary

A new bash script was written to mirror the local AgentMemory service into an OKF bundle submodule. It paginates the export API to avoid engine invocation timeouts, merges the corpus, then commits and pushes with explicit success/failure contracts so cron messages are not silent. This matters because large exports can otherwise fail hard or leave the mirror out of date.

## Facts
- Wrote /Volumes/AI/agentmemory-hooks/mirror-okf.sh (5671 bytes); dirs_created true, verified true, lint skipped because no linter for .sh files.
- Script targets local AgentMemory at http://127.0.0.1:3111 and OKF bundle output /Volumes/AI/agentmemory/agentmemory-okf, using /Volumes/AI/agentmemory-hooks/okf-bridge.py for transformation.
- Loads AGENTMEMORY_SECRET from ~/.agentmemory/.env; if missing it prints AUTH_FAILED and exits 1.
- Calls /agentmemory/export?maxSessions=500&offset=M with a Bearer token; retries up to 3 times with a 90-second timeout and merges sessions and observations across pages.
- Global scopes are taken from the final page because they are returned identically on every page; included scopes cover memories, summaries, profiles, graphNodes, graphEdges, semanticMemories, proceduralMemories, actions, actionEdges, sentinels, sketches, crystals, facets, lessons, insights, routines, signals, checkpoints, accessLogs, version, and exportedAt.
- Failure contract prints AUTH_FAILED, EXPORT_FAILED, or BRIDGE_FAILED and exits 1; success prints COMMITTED_AND_PUSHED, COMMITTED_LOCAL_ONLY, or NO_CHANGES, optionally followed by PARENT_POINTER_BUMPED.

## Concepts
- AgentMemory export pagination
- OKF bundle submodule sync
- bash cron automation
- Bearer token auth
- failure exit codes

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`
- `/Volumes/AI/agentmemory/agentmemory-okf`
- `/Volumes/AI/agentmemory-hooks/okf-bridge.py`
- `~/.agentmemory/.env`

_Importance: 6 · Confidence: 1_
