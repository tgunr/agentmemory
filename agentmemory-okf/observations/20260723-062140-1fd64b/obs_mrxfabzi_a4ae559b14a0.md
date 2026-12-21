---
type: CommandRun
title: API function registrations discovered in triggers/api.ts
description: grep for api::* patterns in AgentMemory trigger file
resource: agentmemory://observation/obs_mrxfabzi_a4ae559b14a0
tags: ["API function registration", "HTTP trigger mapping", "REST endpoint definition", "commandrun"]
timestamp: 2026-07-23T11:23:13.323119+00:00
source: agentmemory
session_id: 20260723_062140_1fd64b
importance: 5
confidence: 1
---
# Summary

A terminal grep command identified all api::* function registrations and their corresponding HTTP triggers in the AgentMemory API trigger file. The mappings cover action, crystal, lesson, insight, semantic, and procedural domains, each bound to specific REST endpoints and methods. This establishes the complete surface area of the agent memory API layer.

## Facts
- Command searched /Volumes/AI/agentmemory/src/triggers/api.ts for api::lesson, api::crystal, api::semantic, api::action, api::insight, api::procedural patterns
- Found function registrations at lines 2037-2425 for semantic-list, procedural-list, and action-* (create, update, list, get, edge)
- Found function registrations at lines 3036-3298 for crystallize, crystal-list, lesson-* (save, list, search, strengthen), and insight-* (list, search)
- Each api::* function pairs with an HTTP trigger registering a specific api_path and http_method
- Exit code 0, no errors

## Concepts
- API function registration
- HTTP trigger mapping
- REST endpoint definition

## Files
- `/Volumes/AI/agentmemory/src/triggers/api.ts`

_Importance: 5 · Confidence: 1_
