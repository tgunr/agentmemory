---
type: FileRead
title: Read types.ts SessionSummary and HookType definitions
description: Lines 107-128 of /Volumes/AI/agentmemory/src/types.ts
resource: agentmemory://observation/obs_mrtmj4jd_806ac05e1322
tags: ["TypeScript interfaces", "Hook lifecycle events", "Session summary schema", "fileread"]
timestamp: 2026-07-20T19:34:56.182324+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 2
confidence: 1
---
# Summary

Read a portion of the agent memory project's type definitions, covering the SessionSummary interface and the start of the HookType union. The SessionSummary captures session metadata including decisions, modified files, and concepts. The HookType enumeration defines lifecycle hook event names.

## Facts
- SessionSummary interface fields: sessionId, project, createdAt, title, narrative, keyDecisions (string[]), filesModified (string[]), concepts (string[]), observationCount (number)
- HookType union includes: session_start, prompt_submit, pre_tool_use, post_tool_use, post_tool_call, post_tool_failure, pre_compact, subagent_start, subagent_stop
- File has 952 total lines; output truncated after line 128

## Concepts
- TypeScript interfaces
- Hook lifecycle events
- Session summary schema

## Files
- `/Volumes/AI/agentmemory/src/types.ts`

_Importance: 2 · Confidence: 1_
