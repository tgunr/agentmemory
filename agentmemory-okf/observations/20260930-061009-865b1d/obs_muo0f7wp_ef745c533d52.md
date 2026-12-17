---
type: CommandRun
title: Analyze store file sizes and exported constants
description: Quantifying scale of state management files
resource: agentmemory://observation/obs_muo0f7wp_ef745c533d52
tags: ["state management", "TypeScript stores", "code complexity", "commandrun"]
timestamp: 2026-09-30T11:16:18.503206+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 3
confidence: 1
---
# Summary

The command was executed to assess the complexity and scale of the application's state management layer. The line counts indicate that gateway.ts and projects.ts are significant files that may require refactoring or splitting due to their size.

## Facts
- Total lines across identified store files: 5966
- src/store/gateway.ts is the largest file with 2606 lines
- src/store/projects.ts has 1587 lines
- src/store/profile.ts has 1188 lines
- src/store/connections.ts has 559 lines
- src/store/project-scope.ts has 26 lines

## Concepts
- state management
- TypeScript stores
- code complexity

## Files
- `src/store/profile.ts`
- `src/store/project-scope.ts`
- `src/store/projects.ts`
- `src/store/gateway.ts`
- `src/store/connections.ts`

_Importance: 3 · Confidence: 1_
