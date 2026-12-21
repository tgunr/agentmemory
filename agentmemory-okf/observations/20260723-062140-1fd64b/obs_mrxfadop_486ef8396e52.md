---
type: Search
title: Discovered memory API endpoints in triggers/api.ts
description: grep for consolidate, lesson, crystal, semantic patterns
resource: agentmemory://observation/obs_mrxfadop_486ef8396e52
tags: ["API route registration", "memory consolidation", "crystal memory", "lesson memory", "semantic memory", "search"]
timestamp: 2026-07-23T11:23:15.525465+00:00
source: agentmemory
session_id: 20260723_062140_1fd64b
importance: 5
confidence: 1
---
# Summary

A grep search across api.ts revealed HTTP API handler registrations for memory consolidation pipelines, semantic memory listing, crystal creation/listing with auto-crystallization, and lesson save/list endpoints. These map to underlying mem::* trigger functions and expose REST routes for the agent memory system.

## Facts
- File: /Volumes/AI/agentmemory/src/triggers/api.ts
- api::consolidate registered at line 1134, POST /agentmemory/consolidate, triggers mem::consolidate
- api::consolidate-pipeline registered at line 1720, POST /agentmemory/consolidate-pipeline, triggers mem::consolidate-pipeline
- api::semantic-list registered at line 2037, GET /agentmemory/semantic, lists SemanticMemory from KV.semantic
- api::crystallize registered at line 3036, POST /agentmemory/crystals/create, triggers mem::crystallize
- api::crystal-list registered at line 3046, GET /agentmemory/crystals, triggers mem::crystal-list
- api::auto-crystallize registered at line 3062, POST /agentmemory/crystals/auto, triggers mem::auto-crystallize
- api::lesson-save registered at line 3159, POST /agentmemory/lessons, triggers mem::lesson-save
- api::lesson-list registered at line 3181, triggers mem::lesson-list
- Line 204 describes periodic session summarization into semantic facts and procedures

## Concepts
- API route registration
- memory consolidation
- crystal memory
- lesson memory
- semantic memory

## Files
- `/Volumes/AI/agentmemory/src/triggers/api.ts`

_Importance: 5 · Confidence: 1_
