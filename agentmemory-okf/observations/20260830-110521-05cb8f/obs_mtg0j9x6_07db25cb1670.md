---
type: CommandRun
title: AgentMemory search via local HTTP API returned two kilo sessions
description: POST to http://127.0.0.1:3111/agentmemory/search with query "memory system", limit 2
resource: agentmemory://observation/obs_mtg0j9x6_07db25cb1670
tags: ["AgentMemory API", "HTTP bearer auth", "kilo", "okf-kilo", "commandrun"]
timestamp: 2026-08-30T16:17:35.989643+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 4
confidence: 1
---
# Summary

A shell script queried the local AgentMemory search API using a bearer token from ~/.agentmemory/.env. The search for "memory system" returned two kilo-related memory observations about codebase search issues and find_memories.sh documentation conformance, both tagged with okf/kilo concepts.

## Facts
- Secret loaded from ~/.agentmemory/.env via AGENTMEMORY_SECRET
- API returned count: None and 2 results
- Result id mem_mspe31k4_700a76ed0ad7 titled "# I find out why the code base search is not working for kilo." from session a6e7e52d-c951-4098-8434-e10bf02e25ce (2025-11-17)
- Result id mem_mspe34ub_4707882f7c84 titled "# find_memories.sh is not conforming to its documentation. We nned to fix this" from session c07571c0-ada2-4c50-8de3-a366016d6483 (2025-11-24)
- Both results have concepts ['okf', 'okf-kilo', 'kilo']
- Response saved to /tmp/am-search.json

## Concepts
- AgentMemory API
- HTTP bearer auth
- kilo
- okf-kilo

## Files
- `/tmp/am-search.json`
- `~/.agentmemory/.env`

_Importance: 4 · Confidence: 1_
