---
type: file_edit
title: Enable toggleLabel for project-switcher status bar item
description: Uncommented and wired toggleLabel to copy.toggleProject in use-statusbar-items.tsx
resource: agentmemory://observation/obs_mun4rlnc_f52aa45dc187
tags: ["status bar items", "project switcher", "i18n toggleLabel", "file_edit"]
timestamp: 2026-09-29T20:30:08.471102+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 5
confidence: 1
---
# Summary

Enabled the project-switcher status bar item's toggle label by replacing placeholder comments with the actual toggleLabel property referencing copy.toggleProject. The prerequisite i18n entries appear to already be in place.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx
- Project-switcher status bar item now has lockedVisible: true, toggleLabel: copy.toggleProject
- Removed TODO comments about needing i18n block projectSwitcher: { title, allProjects, newProject } in en.ts and types.ts
- This makes the item appear in the right-click "Show in status bar" menu

## Concepts
- status bar items
- project switcher
- i18n toggleLabel

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 5 · Confidence: 1_
