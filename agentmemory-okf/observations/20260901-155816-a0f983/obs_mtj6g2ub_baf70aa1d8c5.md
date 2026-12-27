---
type: CommandRun
title: Python script probes local agent memory API for provider usage
description: Ran inline Python to query http://127.0.0.1:3111/agentmemory/search with bearer auth from ~/.agentmemory/.env
resource: agentmemory://observation/obs_mtj6g2ub_baf70aa1d8c5
tags: ["AgentMemory search API", "bearer token authentication", "okf provider routing", "local memory inspection", "commandrun"]
timestamp: 2026-09-01T21:26:23.070897+00:00
source: agentmemory
session_id: 20260901_155816_a0f983
importance: 5
confidence: 1
---
# Summary

An inline Python script was executed to probe the local AgentMemory search API. It authenticated using a bearer token read from ~/.agentmemory/.env, sent four different search queries, and counted occurrences of okf-* provider identifiers in the response bodies to see which memory providers served each query. Results indicate chatgpt and hermes served SwiftUI/Xcode queries, while abacus served laser engraving and brisket queries, and hermes served leveling rig.

## Facts
- Script read AGENTMEMORY_SECRET from ~/.agentmemory/.env
- POSTed JSON queries to http://127.0.0.1:3111/agentmemory/search with Authorization: Bearer {secret}
- Tested queries: 'SwiftUI Xcode Instruments', 'laser engrave acrylic', 'brisket recipe', 'leveling rig'
- Counts provider tokens okf-grok, okf-claude, okf-abacus, okf-chatgpt, okf-hermes, okf-kilo in raw JSON response
- 'SwiftUI Xcode Instruments' matched okf-chatgpt (4) and okf-hermes (2)
- 'laser engrave acrylic' matched okf-abacus (6)
- 'brisket recipe' matched okf-abacus (3)
- 'leveling rig' matched okf-hermes (5)
- Exit code 0, no errors

## Concepts
- AgentMemory search API
- bearer token authentication
- okf provider routing
- local memory inspection

## Files
- `~/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
