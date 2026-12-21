---
type: CommandRun
title: Search for sdk.trigger calls in agentmemory function files
description: Grep across enrich.ts, audit.ts, lessons.ts, summarize.ts returned no matches
resource: agentmemory://observation/obs_mrxhts9e_a8336c85d872
tags: ["grep search", "SDK trigger invocation", "TypeScript function modules", "commandrun"]
timestamp: 2026-07-23T12:34:20.110761+00:00
source: agentmemory
session_id: 20260723_062140_1fd64b
importance: 3
confidence: 1
---
# Summary

A grep search for sdk.trigger calls across four agentmemory function files returned zero matches. This suggests the SDK trigger is not referenced directly in those files or the pattern/name differs, which may indicate the functionality is called differently or not at all.

## Facts
- Command ran: grep -n "sdk\.trigger" on /Volumes/AI/agentmemory/src/functions/enrich.ts, audit.ts, lessons.ts, summarize.ts
- Output was empty with exit_code 0 and no error
- No occurrences of "sdk.trigger" found in those four files (grep errors suppressed via 2>/dev/null)

## Concepts
- grep search
- SDK trigger invocation
- TypeScript function modules

## Files
- `/Volumes/AI/agentmemory/src/functions/enrich.ts`
- `/Volumes/AI/agentmemory/src/functions/audit.ts`
- `/Volumes/AI/agentmemory/src/functions/lessons.ts`
- `/Volumes/AI/agentmemory/src/functions/summarize.ts`

_Importance: 3 · Confidence: 1_
