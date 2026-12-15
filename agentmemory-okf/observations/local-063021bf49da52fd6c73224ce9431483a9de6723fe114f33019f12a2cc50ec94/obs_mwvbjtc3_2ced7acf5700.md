---
type: CommandRun
title: TypeScript compilation check
description: Running tsc --noEmit in desktop app
resource: agentmemory://observation/obs_mwvbjtc3_2ced7acf5700
tags: ["TypeScript type mismatch", "TS2741 error", "ProjectInfo interface", "commandrun"]
timestamp: 2026-11-24T23:21:36.579519+00:00
source: agentmemory
session_id: local-063021bf49da52fd6c73224ce9431483a9de6723fe114f33019f12a2cc50ec94
importance: 6
confidence: 1
---
# Summary

The TypeScript compiler identified several type mismatches in the test suite. Specifically, literal objects being passed to 'ProjectInfo' types are missing the required 'parent_id' field, indicating a schema mismatch or incomplete test data updates.

## Facts
- Command executed: npx tsc --noEmit
- Multiple TS2741 errors detected across test files
- Errors stem from missing 'parent_id' property in objects assigned to 'ProjectInfo' type

## Concepts
- TypeScript type mismatch
- TS2741 error
- ProjectInfo interface

## Files
- `src/app/chat/sidebar/projects/workspace-groups.test.ts`
- `src/store/projects.test.ts`
- `src/store/session-color.test.ts`

_Importance: 6 · Confidence: 1_
