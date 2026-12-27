---
type: CommandRun
title: Probed AgentMemory recall endpoints with wildcard query
description: POST /memory_lesson_recall and /memory_recall returned empty results
resource: agentmemory://observation/obs_mtg0imbs_24d961f94451
tags: ["API endpoint probing", "Bearer token authentication", "wildcard memory recall", "localhost API server", "commandrun"]
timestamp: 2026-08-30T16:17:05.411834+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 5
confidence: 1
---
# Summary

The agent tested two AgentMemory API endpoints on localhost:3111 using a Bearer token from ~/.agentmemory/.env, sending a wildcard "*" query to both /memory_lesson_recall and /memory_recall. Both calls returned empty results, suggesting no matching memories exist for the wildcard query. The command was flagged by a security scan for piping curl output to python3 and using a schemeless URL, but was auto-approved.

## Facts
- Secret loaded from ~/.agentmemory/.env via AGENTMEMORY_SECRET
- Called POST http://127.0.0.1:3111/agentmemory/memory_lesson_recall with body {"query":"*","limit":3}
- Called POST http://127.0.0.1:3111/agentmemory/memory_recall with body {"query":"*","limit":3}
- Both endpoints returned empty/no JSON body (only echo headers printed)
- Security scan flagged MEDIUM schemeless URL and HIGH pipe to interpreter (curl | python3); auto-approved
- Exit code 0, no stderr error

## Concepts
- API endpoint probing
- Bearer token authentication
- wildcard memory recall
- localhost API server

## Files
- `~/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
