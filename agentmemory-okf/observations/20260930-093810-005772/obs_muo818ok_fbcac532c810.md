---
type: file_edit
title: Remove SETTINGS_ROUTE import from statusbar hook
description: Patch edit on use-statusbar-items.tsx
resource: agentmemory://observation/obs_muo818ok_fbcac532c810
tags: ["TypeScript import cleanup", "dead code removal", "file_edit"]
timestamp: 2026-09-30T14:49:23.248110+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 4
confidence: 1
---
# Summary

A patch edit removed the unused SETTINGS_ROUTE import from use-statusbar-items.tsx, simplifying the import to only CRON_ROUTE and WEBHOOKS_ROUTE. The edit succeeded; linting was skipped for the .tsx file type.

## Facts
- Removed SETTINGS_ROUTE from import statement, keeping CRON_ROUTE and WEBHOOKS_ROUTE from '../../routes'
- File modified: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx
- Patch applied successfully; lint skipped because no linter for .tsx files

## Concepts
- TypeScript import cleanup
- dead code removal

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 4 · Confidence: 1_
