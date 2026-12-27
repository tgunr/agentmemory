---
type: file_edit
title: Update project scope test reset to ALL_PROJECTS constant
description: session-context-rail.dom.test.tsx state reset
resource: agentmemory://observation/obs_muo8ah97_01837baf77ed
tags: ["test state reset", "project scope constant", "file_edit"]
timestamp: 2026-09-30T14:56:34.264218+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 4
confidence: 1
---
# Summary

Updated a test state reset to use the ALL_PROJECTS constant instead of the literal 'all' string, aligning the test setup with the project scope representation.

## Facts
- Changed $projectScope.set('all') to $projectScope.set(ALL_PROJECTS)
- File modified: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/session-context-rail.dom.test.tsx
- Patch succeeded with a single-line diff

## Concepts
- test state reset
- project scope constant

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/session-context-rail.dom.test.tsx`

_Importance: 4 · Confidence: 1_
