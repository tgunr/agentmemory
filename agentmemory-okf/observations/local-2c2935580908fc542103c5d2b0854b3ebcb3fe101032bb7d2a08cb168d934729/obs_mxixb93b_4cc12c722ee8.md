---
type: CommandRun
title: Located archive/confirmDialog in project-menu.tsx
description: Grep of the desktop project menu component for archive action and dialog definitions
resource: agentmemory://observation/obs_mxixb93b_4cc12c722ee8
tags: ["React project actions", "dropdown menu", "ActionItemSpec", "useProjectActions hook", "archive confirmation dialog", "commandrun"]
timestamp: 2026-12-11T11:49:30.695739+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 2
confidence: 1
---
# Summary

A grep search mapped where the archive action, archive item, and confirmation dialog are defined and consumed in the desktop project menu component. This clarifies the module structure for modifying project action menus without disturbing related action items.

## Facts
- Searched ~/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/project-menu.tsx for "const archive", "archiveItem", and "confirmDialog"
- Line 99 defines const archive, line 196 defines archiveItem as ActionItemSpec | null gated on project.isAuto, and line 200 defines confirmDialog
- Line 212 returns { archiveItem, confirmDialog, dangerItem, identityItems, pathItems } from the useProjectActions logic
- archiveItem is rendered at line 334 using DROPDOWN_KIT and at line 418 using kit via renderActionItem
- Command exited with code 0 and produced no errors

## Concepts
- React project actions
- dropdown menu
- ActionItemSpec
- useProjectActions hook
- archive confirmation dialog

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/project-menu.tsx`

_Importance: 2 · Confidence: 1_
