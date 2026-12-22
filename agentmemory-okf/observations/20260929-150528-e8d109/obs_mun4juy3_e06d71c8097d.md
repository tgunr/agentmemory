---
type: file_edit
title: Remove toggleLabel from project switcher status bar item
description: use-statusbar-items.tsx patch deactivates toggleLabel pending i18n
resource: agentmemory://observation/obs_mun4juy3_e06d71c8097d
tags: ["status bar item configuration", "i18n localization", "React TypeScript component", "file_edit"]
timestamp: 2026-09-29T20:24:07.272199+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 5
confidence: 1
---
# Summary

A patch edit removed the active toggleLabel from the project-switcher menu item in the status bar, leaving it commented out with a note that an i18n block needs to be added to en.ts and types.ts before it can appear in the right-click "Show in status bar" menu. The trailing comma after lockedVisible was also removed.

## Facts
- Removed `toggleLabel: copy.toggleProject` from the project-switcher status bar item
- Changed `lockedVisible: true,` to `lockedVisible: true` (removed trailing comma)
- Added commented-out i18n instructions referencing `projectSwitcher: { title, allProjects, newProject }` block in en.ts and types.ts
- File modified: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx
- Patch applied successfully; lint skipped for .tsx files

## Concepts
- status bar item configuration
- i18n localization
- React TypeScript component

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 5 · Confidence: 1_
