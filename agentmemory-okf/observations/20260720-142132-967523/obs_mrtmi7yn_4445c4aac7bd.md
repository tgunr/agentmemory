---
type: CommandRun
title: Inspected KV summaries key and KV get/list signatures
description: Terminal grep in /Volumes/AI/agentmemory for summary storage and access methods
resource: agentmemory://observation/obs_mrtmi7yn_4445c4aac7bd
tags: ["KV store", "session summaries", "TypeScript generics", "context assembly", "summarization pipeline", "commandrun"]
timestamp: 2026-07-20T19:34:13.962029+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 3
confidence: 1
---
# Summary

The terminal inspection located the storage key for session summaries and the KV get/list signatures. It also showed how context retrieval and summarize writing use KV.summaries, clarifying the summary flow. This is useful for auditing or modifying summary persistence.

## Facts
- Command completed with exit_code 0.
- /Volumes/AI/agentmemory/src/state/schema.ts line 7 maps KV.summaries to the key 'mem:summaries'.
- /Volumes/AI/agentmemory/src/state/kv.ts line 6 exposes async get<T = unknown>(scope: string, key: string): Promise<T | null>.
- /Volumes/AI/agentmemory/src/state/kv.ts line 41 exposes async list<T = unknown>(scope: string): Promise<T[]>.
- /Volumes/AI/agentmemory/src/functions/context.ts lines 144-152 build summariesPerSession with Promise.all, call kv.get<SessionSummary>(KV.summaries, s.id).catch(() => null), and assign summary from summariesPerSession[i].
- /Volumes/AI/agentmemory/src/functions/summarize.ts line 359 writes with await kv.set(KV.summaries, sessionId, summary).

## Concepts
- KV store
- session summaries
- TypeScript generics
- context assembly
- summarization pipeline

## Files
- `/Volumes/AI/agentmemory/src/state/schema.ts`
- `/Volumes/AI/agentmemory/src/state/kv.ts`
- `/Volumes/AI/agentmemory/src/functions/context.ts`
- `/Volumes/AI/agentmemory/src/functions/summarize.ts`

_Importance: 3 · Confidence: 1_
