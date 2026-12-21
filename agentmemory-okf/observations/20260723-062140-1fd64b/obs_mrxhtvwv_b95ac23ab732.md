---
type: Search
title: Inventory of sdk.registerFunction calls across agentmemory functions
description: Grep of /Volumes/AI/agentmemory/src/functions/*.ts mapping registered MCP-style function IDs to files
resource: agentmemory://observation/obs_mrxhtvwv_b95ac23ab732
tags: ["SDK function registration", "mem:: namespace convention", "sdk.trigger cross-function calls", "TypeScript plugin modules", "agentmemory", "search"]
timestamp: 2026-07-23T12:34:24.842728+00:00
source: agentmemory
session_id: 20260723_062140_1fd64b
importance: 3
confidence: 1
---
# Summary

A grep was run to inventory how the agentmemory plugin exposes functions through the SDK. The result shows a consistent pattern: each module registers one or more namespaced function IDs (mem::*) via sdk.registerFunction, and some pipelines chain work with sdk.trigger calls to other functions like mem::reflect and mem::obsidian-export. This establishes the extension points for adding or auditing new memory functions.

## Facts
- The project lives at /Volumes/AI/agentmemory and its plugin functions are defined in src/functions/*.ts.
- All function registrations use sdk.registerFunction with a "mem::" namespace prefix, e.g. mem::action-create, mem::action-update, mem::action-edge-create, mem::action-list, mem::action-get in actions.ts.
- auto-forget.ts registers mem::auto-forget; branch-aware.ts registers mem::detect-worktree, mem::list-worktrees, mem::branch-sessions; cascade.ts registers mem::cascade-update.
- checkpoints.ts registers mem::checkpoint-create (line 9), mem::checkpoint-resolve (87), mem::checkpoint-list (181), mem::checkpoint-expire (201).
- claude-bridge.ts registers mem::claude-bridge-read (77) and mem::claude-bridge-sync (114).
- compress.ts registers mem::compress (73) and calls sdk.trigger at lines 196 and 205; consolidate.ts registers mem::consolidate; consolidation-pipeline.ts registers mem::consolidate-pipeline (50) and calls sdk.trigger for mem::reflect (line 138) and mem::obsidian-export (line 252).
- context.ts registers mem::context; crystallize.ts registers mem::crystallize (23), mem::crystal-list (108), mem::crystal-get (133), mem::auto-crystallize (148); compress-file.ts registers a function at line 100; consolidate.ts is at line 70.
- grep exit code 0, no errors, output truncated by head -30 so later matches (e.g. mem::reflect definition) were not shown.

## Concepts
- SDK function registration
- mem:: namespace convention
- sdk.trigger cross-function calls
- TypeScript plugin modules
- agentmemory

## Files
- `/Volumes/AI/agentmemory/src/functions/actions.ts`
- `/Volumes/AI/agentmemory/src/functions/auto-forget.ts`
- `/Volumes/AI/agentmemory/src/functions/branch-aware.ts`
- `/Volumes/AI/agentmemory/src/functions/cascade.ts`
- `/Volumes/AI/agentmemory/src/functions/checkpoints.ts`
- `/Volumes/AI/agentmemory/src/functions/claude-bridge.ts`
- `/Volumes/AI/agentmemory/src/functions/compress-file.ts`
- `/Volumes/AI/agentmemory/src/functions/compress.ts`
- `/Volumes/AI/agentmemory/src/functions/consolidate.ts`
- `/Volumes/AI/agentmemory/src/functions/consolidation-pipeline.ts`
- `/Volumes/AI/agentmemory/src/functions/context.ts`
- `/Volumes/AI/agentmemory/src/functions/crystallize.ts`

_Importance: 3 · Confidence: 1_
