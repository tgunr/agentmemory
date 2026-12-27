---
type: Search
title: Search mem:: SDK function references in agentmemory source
description: Content search across /Volumes/AI/agentmemory/src for memory function registrations and triggers (31 matches)
resource: agentmemory://observation/obs_mrto1ood_4210a75c83d9
tags: ["memory SDK function registration", "sdk.trigger / function_id dispatch", "consolidation pipeline", "crystallization / auto-crystallization", "lesson save and reflection loop", "audit logging (recordAudit)", "MCP server and HTTP API triggers", "TypeScript", "search"]
timestamp: 2026-07-20T20:17:21.704149+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 5
confidence: 1
---
# Summary

A content search was run to map how the memory SDK functions are registered and invoked throughout the agentmemory codebase. The results show a consistent pattern of sdk.registerFunction definitions in src/functions plus sdk.trigger calls from the MCP server, HTTP API triggers, and event pipelines. This mapping is useful for tracing the observe/consolidate/crystallize/lesson lifecycle and their audit logging.

## Facts
- 31 matches total across *.ts files in /Volumes/AI/agentmemory/src
- src/index.ts:587 triggers mem::consolidate-pipeline with empty payload
- src/functions/crystallize.ts:23 registers "mem::crystallize"; calls mem::lesson-save at line 78; registers "mem::auto-crystallize" at line 148; triggers mem::crystallize at line 209 with payload
- src/triggers/events.ts:53 triggers mem::observe with event data
- src/functions/observe.ts:44 registers "mem::observe"
- src/functions/consolidate.ts:70 registers "mem::consolidate"; lines 178, 199 record audit entries "evolve" with mem::consolidate; line 219 records audit "remember"
- src/mcp/server.ts:481 triggers mem::consolidate-pipeline; line 677 triggers mem::action-create; line 1028 triggers mem::crystallize; line 1101 triggers mem::lesson-save
- src/functions/lessons.ts:19 registers "mem::lesson-save"; audits "lesson_strengthen" (line 44) and "lesson_save" (line 82)
- src/functions/context.ts:99 comment references mem::lesson-save / mem::reflect closing the loop
- src/triggers/api.ts calls mem::observe at 341, mem::consolidate at 1088, mem::consolidate-pipeline at 1673, mem::action-create at 2282, mem::crystallize at 2989, mem::auto-crystallize at 3014, mem::lesson-save at 3114
- src/functions/evict.ts:89 triggers mem::consolidate-pipeline
- src/functions/consolidation-pipeline.ts:50 registers "mem::consolidate-pipeline"; line 261 records audit "consolidate"
- src/functions/actions.ts:9 registers "mem::action-create"; line 85 records audit "action_create"
- Exposed SDK function surface: mem::observe, mem::consolidate, mem::consolidate-pipeline, mem::crystallize, mem::auto-crystallize, mem::action-create, mem::lesson-save

## Concepts
- memory SDK function registration
- sdk.trigger / function_id dispatch
- consolidation pipeline
- crystallization / auto-crystallization
- lesson save and reflection loop
- audit logging (recordAudit)
- MCP server and HTTP API triggers
- TypeScript

## Files
- `/Volumes/AI/agentmemory/src/index.ts`
- `/Volumes/AI/agentmemory/src/functions/crystallize.ts`
- `/Volumes/AI/agentmemory/src/triggers/events.ts`
- `/Volumes/AI/agentmemory/src/functions/observe.ts`
- `/Volumes/AI/agentmemory/src/functions/consolidate.ts`
- `/Volumes/AI/agentmemory/src/mcp/server.ts`
- `/Volumes/AI/agentmemory/src/functions/lessons.ts`
- `/Volumes/AI/agentmemory/src/functions/context.ts`
- `/Volumes/AI/agentmemory/src/triggers/api.ts`
- `/Volumes/AI/agentmemory/src/functions/evict.ts`
- `/Volumes/AI/agentmemory/src/functions/consolidation-pipeline.ts`
- `/Volumes/AI/agentmemory/src/functions/actions.ts`

_Importance: 5 · Confidence: 1_
