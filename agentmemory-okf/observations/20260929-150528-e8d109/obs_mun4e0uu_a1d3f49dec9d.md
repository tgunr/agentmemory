---
type: file_edit
title: Added ProjectSwitcher import to use-statusbar-items hook
description: Patch applied to /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx
resource: agentmemory://observation/obs_mun4e0uu_a1d3f49dec9d
tags: ["TypeScript imports", "React components", "sidebar switchers", "プロジェクトスイッチャー", "file_edit"]
timestamp: 2026-09-29T20:19:34.994855+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 5
confidence: 1
---
# Summary

A patch inserted a new import statement for ProjectSwitcher into the use-statusbar-items.tsx hook file. The import references the project-dropdown-switcher component from the chat sidebar directory. This likely enables project switching functionality in the statusbar items hook.

## Facts
- Added import line: import { ProjectSwitcher } from '@/app/chat/sidebar/project-dropdown-switcher'
- Import placed between ProfileSwitcher and CommandCenterSection imports
- Patch succeeded with success: true
- Linting skipped because no linter exists for .tsx files

## Concepts
- TypeScript imports
- React components
- sidebar switchers
- プロジェクトスイッチャー

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 5 · Confidence: 1_
