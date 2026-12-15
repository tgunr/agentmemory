---
type: FileRead
title: Read workspace-groups.ts logic
description: Inspecting session overlay logic in sidebar projects
resource: agentmemory://observation/obs_ms7bu837_e2b84f2e385e
tags: ["session management", "TypeScript", "sidebar UI logic", "data merging", "fileread"]
timestamp: 2026-07-30T09:44:24.686512+00:00
source: agentmemory
session_id: 20260729_183908_b2df90
importance: 3
confidence: 1
---
# Summary

The user inspected the implementation of `overlayLivePreviews` in the workspace groups TypeScript file. This function is responsible for aggregating live session data into the sidebar project tree view.

## Facts
- Function `overlayLivePreviews` merges live sessions into project overview previews.
- Live sessions take precedence over base sessions in the preview map.
- Results are sorted by `sessionRecency` and limited by a `limit` parameter.
- Handles detached sessions via `isDetachedSession` and `NO_PROJECT_ID`.

## Concepts
- session management
- TypeScript
- sidebar UI logic
- data merging

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/workspace-groups.ts`

_Importance: 3 · Confidence: 1_
