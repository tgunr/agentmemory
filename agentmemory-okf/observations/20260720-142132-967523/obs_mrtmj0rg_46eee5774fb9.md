---
type: FileRead
title: Read session context assembly logic
description: /Volumes/AI/agentmemory/src/functions/context.ts lines 138-157
resource: agentmemory://observation/obs_mrtmj0rg_46eee5774fb9
tags: ["Session summarization", "KV store operations", "Context assembly", "fileread"]
timestamp: 2026-07-20T19:34:51.284609+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 2
confidence: 1
---
# Summary

Read a portion of context.ts showing how recent sessions are sorted, limited to 10, and their summaries retrieved from a KV store to build context blocks containing title, narrative, decisions, and modified files. The output was truncated at line 157, indicating more logic follows. This is part of session context assembly for the AI agent memory system.

## Facts
- File path: /Volumes/AI/agentmemory/src/functions/context.ts
- Total lines: 234, file size: 7821 bytes
- Read lines 138-157, output truncated (hint: use offset=158 to continue)
- Sessions are sorted by startedAt descending and sliced to top 10
- SessionSummary objects are fetched from KV store via kv.get(KV.summaries, s.id)
- Summary blocks are built with title, narrative, keyDecisions (joined by "; "), and filesModified (joined by ", ")
- Block type is set to "summary"

## Concepts
- Session summarization
- KV store operations
- Context assembly

## Files
- `/Volumes/AI/agentmemory/src/functions/context.ts`

_Importance: 2 · Confidence: 1_
