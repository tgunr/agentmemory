---
type: Search
title: Search for "lesson/Lesson/action/Action" in agentmemory src
description: files_only search of /Volumes/AI/agentmemory/src matched 50 files
resource: agentmemory://observation/obs_mrto1c31_ba29a5caca1e
tags: ["agentmemory", "lessons", "actions", "TypeScript source search", "consolidation pipeline", "memory schema", "search"]
timestamp: 2026-07-20T20:17:05.385954+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 5
confidence: 1
---
# Summary

A search across the agentmemory source tree was run to locate files mentioning lessons or actions, returning 50 matches. The most relevant hits are dedicated modules like src/functions/lessons.ts and src/functions/actions.ts, alongside consolidation and type/schema files that likely reference these concepts. This narrows the investigation area for how lessons and actions are modeled and processed.

## Facts
- Search pattern was "lesson|Lesson|action|Action" (case-sensitive variants) in path /Volumes/AI/agentmemory/src
- total_count was 50 files, output_mode files_only
- Key files directly relevant: src/functions/lessons.ts and src/functions/actions.ts appear to implement the lesson/action feature domains
- Other matched files include core types (src/types.ts), schema (src/state/schema.ts), consolidation pipeline (src/functions/consolidation-pipeline.ts, src/functions/consolidate.ts, src/functions/crystallize.ts), and prompting (src/prompts/consolidation.ts, src/prompts/reflect.ts, src/prompts/graph-extraction.ts)
- Additional matches include CLI entry (src/cli.ts, src/cli/remove-plan.ts), memory core (src/functions/remember.ts, observe.ts, reflect.ts, replay.ts, smart-search.ts), and graph/mesh/relations files

## Concepts
- agentmemory
- lessons
- actions
- TypeScript source search
- consolidation pipeline
- memory schema

## Files
- `/Volumes/AI/agentmemory/src/functions/lessons.ts`
- `/Volumes/AI/agentmemory/src/functions/actions.ts`
- `/Volumes/AI/agentmemory/src/types.ts`
- `/Volumes/AI/agentmemory/src/state/schema.ts`
- `/Volumes/AI/agentmemory/src/functions/consolidation-pipeline.ts`
- `/Volumes/AI/agentmemory/src/functions/consolidate.ts`
- `/Volumes/AI/agentmemory/src/functions/crystallize.ts`
- `/Volumes/AI/agentmemory/src/prompts/consolidation.ts`
- `/Volumes/AI/agentmemory/src/prompts/reflect.ts`
- `/Volumes/AI/agentmemory/src/prompts/graph-extraction.ts`
- `/Volumes/AI/agentmemory/src/cli.ts`
- `/Volumes/AI/agentmemory/src/cli/remove-plan.ts`
- `/Volumes/AI/agentmemory/src/functions/remember.ts`
- `/Volumes/AI/agentmemory/src/functions/observe.ts`
- `/Volumes/AI/agentmemory/src/functions/reflect.ts`
- `/Volumes/AI/agentmemory/src/functions/replay.ts`
- `/Volumes/AI/agentmemory/src/functions/smart-search.ts`
- `/Volumes/AI/agentmemory/src/functions/graph.ts`
- `/Volumes/AI/agentmemory/src/functions/mesh.ts`
- `/Volumes/AI/agentmemory/src/functions/relations.ts`

_Importance: 5 · Confidence: 1_
