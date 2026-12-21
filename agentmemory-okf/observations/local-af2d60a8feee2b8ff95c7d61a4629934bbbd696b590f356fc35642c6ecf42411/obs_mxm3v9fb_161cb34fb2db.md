---
type: Search
title: Searched desktop code for profile session move actions
description: Grep across TypeScript, TSX, and Python sources for profile move or session migration references
resource: agentmemory://observation/obs_mxm3v9fb_161cb34fb2db
tags: ["profile session relocation", "moveToProfile and moveSessionToProfile search terms", "TypeScript TSX Python grep search", "desktop sidebar session actions", "i18n project strings", "project store", "search"]
timestamp: 2026-12-13T17:16:20.471827+00:00
source: agentmemory
session_id: local-af2d60a8feee2b8ff95c7d61a4629934bbbd696b590f356fc35642c6ecf42411
importance: 3
confidence: 1
---
# Summary

The search located profile-session move references in desktop chat sidebar UI, tests, i18n files, and project store code. This provides a starting point for tracing how profile moves or session migrations are implemented and localized.

## Facts
- Ran a recursive case-insensitive grep for moveToProfile, moveSessionToProfile, and Move to profile across TypeScript, TSX, and Python files.
- Scoped search included apps/desktop/src, gateway, hermes_cli, and tui_gateway; node_modules was excluded.
- Command completed successfully with exit code 0 and no error after 5789 ms.
- Matched files include chat sidebar action UI, related tests, project i18n definitions, and project store code.

## Concepts
- profile session relocation
- moveToProfile and moveSessionToProfile search terms
- TypeScript TSX Python grep search
- desktop sidebar session actions
- i18n project strings
- project store

## Files
- `apps/desktop/src/app/chat/sidebar/session-actions-menu.tsx`
- `apps/desktop/src/app/chat/sidebar/session-actions-menu.test.tsx`
- `apps/desktop/src/app/chat/sidebar/session-row-rename-drag.test.tsx`
- `apps/desktop/src/app/chat/sidebar/session-row-actions.test.tsx`
- `apps/desktop/src/i18n/en_projects.ts`
- `apps/desktop/src/i18n/types_projects.ts`
- `apps/desktop/src/store/projects.ts`

_Importance: 3 · Confidence: 1_
