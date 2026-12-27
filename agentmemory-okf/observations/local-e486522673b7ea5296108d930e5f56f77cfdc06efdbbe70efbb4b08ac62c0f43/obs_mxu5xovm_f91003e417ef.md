---
type: CommandRun
title: AgentMemory write-path verification probe after data migration
description: Verified AM remember/search endpoints on localhost:3111 post data move
resource: agentmemory://observation/obs_mxu5xovm_f91003e417ef
tags: ["agentmemory", "migration probe", "write path verification", "HTTP API", "Bearer token auth", "commandrun"]
timestamp: 2026-12-19T08:36:22.450244+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 5
confidence: 1
---
# Summary

A terminal command verified the AgentMemory write path after relocating data to /home/davec/data/agentmemory. It wrote a "migration write probe" memory via the remember endpoint and confirmed retrieval via the search endpoint, which returned 2 matches. The operation completed successfully with exit code 0 in 3131ms.

## Facts
- Ran curl POST to http://127.0.0.1:3111/agentmemory/remember with Bearer token from AGENTMEMORY_SECRET in ~/.agentmemory/.env
- Created memory id mem_mxu5xn1j_89cc0a17e402 titled "migration write probe" under project hermes-migration
- Follow-up search returned matched_count 2 including the newly written migration-probe memory
- Command exit code 0, duration 3131ms, no error; data previously moved to /home/davec/data/agentmemory

## Concepts
- agentmemory
- migration probe
- write path verification
- HTTP API
- Bearer token auth

## Files
- `~/.agentmemory/.env`
- `/home/davec/data/agentmemory`

_Importance: 5 · Confidence: 1_
