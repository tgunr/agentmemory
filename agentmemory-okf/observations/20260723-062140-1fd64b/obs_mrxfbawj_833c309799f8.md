---
type: CommandRun
title: Query agentmemory API for lessons, crystals, actions, semantic, procedural
description: Health check against localhost:3113 agentmemory store
resource: agentmemory://observation/obs_mrxfbawj_833c309799f8
tags: ["agentmemory local API", "memory tiers (lessons, crystals, semantic, procedural)", "action lifecycle suggested → pending → frontier with approval", "jq type error object vs array", "commandrun"]
timestamp: 2026-07-23T11:23:58.575994+00:00
source: agentmemory
session_id: 20260723_062140_1fd64b
importance: 4
confidence: 1
---
# Summary

Inspected the local agentmemory store to see current persisted knowledge. Lessons and crystals are empty, while one pending action exists describing the planned auto-suggest feature with an approval flow. Semantic and procedural queries errored due to jq assuming arrays when the API returned objects, so that data remains unverified.

## Facts
- GET /agentmemory/lessons returned {"lessons": [], "success": true} — empty.
- GET /agentmemory/crystals returned {"crystals": [], "success": true} — empty.
- GET /agentmemory/actions returned one action: id act_mrtqqj4j_cd2ad6ab7cfa, title "Build action auto-suggest (suggested status + suggest-actions + approval)", status pending, priority 4, project /Volumes/AI/agentmemory, createdBy davec, createdAt 2026-07-20T21:32:40.147Z, tags [feature, memory, actions]; description states proposed actions are emitted in 'suggested' state with sourceMemoryIds back-refs, user approval moves them to pending/frontier, humans stay in the loop, no auto-creation of pending actions.
- GET /agentmemory/semantic and /agentmemory/procedural with jq '.[0:2]' failed: "Cannot index object with object" — responses are objects, not arrays (likely success/error-wrapped).
- Overall command exit code 5 (jq parse/index errors) despite the actions call succeeding.

## Concepts
- agentmemory local API
- memory tiers (lessons, crystals, semantic, procedural)
- action lifecycle suggested → pending → frontier with approval
- jq type error object vs array

## Files
- `/Volumes/AI/agentmemory`

_Importance: 4 · Confidence: 1_
