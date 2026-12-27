---
type: Search
title: Session-related files discovered across agentmemory source tree
description: Search for 'sessions' in /Volumes/AI/agentmemory/src returned 42 files
resource: agentmemory://observation/obs_mrtm3qy7_bbd0dfc54e6d
tags: ["session state management", "hermes-sessions", "search"]
timestamp: 2026-07-20T19:22:58.732170+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 5
confidence: 1
---
# Summary

A file search for "sessions" across the agentmemory source tree returned 42 matching files, indicating sessions are a cross-cutting concern. Session state is managed in src/state/hermes-sessions.ts and referenced in functions such as remember.ts, context.ts, and triggers/events.ts. The results span state, functions, triggers, CLI, MCP server, prompts, eval, hooks, and viewer directories.

## Facts
- Search pattern "sessions" matched 42 files under /Volumes/AI/agentmemory/src
- Session state is defined in src/state/hermes-sessions.ts
- Session logic spans state management, triggers, CLI, functions, MCP server, prompts, and viewer layers

## Concepts
- session state management
- hermes-sessions

## Files
- `/Volumes/AI/agentmemory/src/triggers/events.ts`
- `/Volumes/AI/agentmemory/src/config.ts`
- `/Volumes/AI/agentmemory/src/cli.ts`
- `/Volumes/AI/agentmemory/src/triggers/api.ts`
- `/Volumes/AI/agentmemory/src/eval/schemas.ts`
- `/Volumes/AI/agentmemory/src/types.ts`
- `/Volumes/AI/agentmemory/src/mcp/server.ts`
- `/Volumes/AI/agentmemory/src/functions/observe.ts`
- `/Volumes/AI/agentmemory/src/mcp/tools-registry.ts`
- `/Volumes/AI/agentmemory/src/mcp/standalone.ts`
- `/Volumes/AI/agentmemory/src/functions/replay.ts`
- `/Volumes/AI/agentmemory/src/cli/onboarding.ts`
- `/Volumes/AI/agentmemory/src/functions/skill-extract.ts`
- `/Volumes/AI/agentmemory/src/state/schema.ts`
- `/Volumes/AI/agentmemory/src/functions/migrate.ts`
- `/Volumes/AI/agentmemory/src/functions/sentinels.ts`
- `/Volumes/AI/agentmemory/src/functions/auto-forget.ts`
- `/Volumes/AI/agentmemory/src/state/hermes-sessions.ts`
- `/Volumes/AI/agentmemory/src/functions/context.ts`
- `/Volumes/AI/agentmemory/src/functions/consolidate.ts`
- `/Volumes/AI/agentmemory/src/functions/remember.ts`
- `/Volumes/AI/agentmemory/src/functions/snapshot.ts`
- `/Volumes/AI/agentmemory/src/functions/branch-aware.ts`
- `/Volumes/AI/agentmemory/src/functions/recent-searches-sweep.ts`
- `/Volumes/AI/agentmemory/src/functions/timeline.ts`
- `/Volumes/AI/agentmemory/src/prompts/consolidation.ts`
- `/Volumes/AI/agentmemory/src/functions/smart-search.ts`
- `/Volumes/AI/agentmemory/src/prompts/summary.ts`
- `/Volumes/AI/agentmemory/src/functions/obsidian-export.ts`
- `/Volumes/AI/agentmemory/src/functions/search.ts`
- `/Volumes/AI/agentmemory/src/functions/evict.ts`
- `/Volumes/AI/agentmemory/src/functions/verify.ts`
- `/Volumes/AI/agentmemory/src/viewer/index.html`
- `/Volumes/AI/agentmemory/src/functions/migrate-vector-index.ts`
- `/Volumes/AI/agentmemory/src/functions/slots.ts`
- `/Volumes/AI/agentmemory/src/functions/diagnostics.ts`
- `/Volumes/AI/agentmemory/src/functions/export-import.ts`
- `/Volumes/AI/agentmemory/src/functions/summarize.ts`
- `/Volumes/AI/agentmemory/src/functions/patterns.ts`
- `/Volumes/AI/agentmemory/src/functions/file-index.ts`
- `/Volumes/AI/agentmemory/src/functions/profile.ts`
- `/Volumes/AI/agentmemory/src/hooks/sdk-guard.ts`

_Importance: 5 · Confidence: 1_
