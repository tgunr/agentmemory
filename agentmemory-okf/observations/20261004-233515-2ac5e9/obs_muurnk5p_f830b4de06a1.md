---
type: CommandRun
title: Verified AgentMemory read paths: session observations, search, and graph stats
description: POST tool_call terminal check against local AgentMemory API on port 3111
resource: agentmemory://observation/obs_muurnk5p_f830b4de06a1
tags: ["AgentMemory API", "memory search", "graph statistics", "session observations", "commandrun"]
timestamp: 2026-10-05T04:45:14.315533+00:00
source: agentmemory
session_id: 20261004_233515_2ac5e9
importance: 5
confidence: 1
---
# Summary

A Python script queried the local AgentMemory API to confirm the read path works: listing 16 observations for the current session, performing a semantic search that returned 3 results, and fetching graph statistics. The recent service log shows trigger scope mismatches being skipped. This verifies memory recall and graph read endpoints are operational.

## Facts
- Session 20261004_233515_2ac5e9 has 16 observations, including post_tool_call hooks with durations and error statuses
- Search for "hermes memory graph journey" returned 3 results successfully
- Graph stats endpoint returned edge type counts, including related_to: 208, uses: 182, imports: 23, fixes: 10, depends_on: 52, causes: 54
- Service log shows mem:sessions trigger scope skipping mem:access events repeatedly
- Authentication via Bearer token from ~/.agentmemory/.env AGENTMEMORY_SECRET

## Concepts
- AgentMemory API
- memory search
- graph statistics
- session observations

## Files
- `~/.agentmemory/.env`
- `/tmp/agentmemory-service.log`
- `/tmp/agentmemory.stdout.log`

_Importance: 5 · Confidence: 1_
