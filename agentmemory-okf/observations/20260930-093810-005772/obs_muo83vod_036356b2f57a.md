---
type: file_edit
title: Change React key from field.role to field.kind to prevent remount on language pack rename
description: session-context-rail.tsx SessionContextChip list
resource: agentmemory://observation/obs_muo83vod_036356b2f57a
tags: ["React key prop", "component remounting", "focus preservation", "language pack localization", "file_edit"]
timestamp: 2026-09-30T14:51:26.362993+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 5
confidence: 1
---
# Summary

A patch edit changed the React key prop from field.role to field.kind in a SessionContextChip list so that when a language pack renames "Gateway", the chip does not remount and lose focus. Comments were added to document this intent. The edit succeeded with no linting performed.

## Facts
- Changed `key={field.role}` to `key={field.kind}` in the SessionContextChip map
- Added comments: language pack renaming "Gateway" must not remount the chip and drop its focus
- File modified: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/session-context-rail.tsx
- Lint skipped: no linter for .tsx files

## Concepts
- React key prop
- component remounting
- focus preservation
- language pack localization

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/session-context-rail.tsx`

_Importance: 5 · Confidence: 1_
