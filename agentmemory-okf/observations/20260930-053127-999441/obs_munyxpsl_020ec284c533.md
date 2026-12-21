---
type: CommandRun
title: Git diff shows ProjectSwitcher added to statusbar and pnpm packageManager set
description: Terminal command in ~/.hermes/hermes-agent comparing use-statusbar-items.tsx and package.json, plus i18n types.ts grep
resource: agentmemory://observation/obs_munyxpsl_020ec284c533
tags: ["git diff", "statusbar items", "ProjectSwitcher", "packageManager", "pnpm", "i18n types", "commandrun"]
timestamp: 2026-09-30T10:34:42.257383+00:00
source: agentmemory
session_id: 20260930_053127_999441
importance: 5
confidence: 1
---
# Summary

A terminal command inspected uncommitted changes in the Hermes agent repository. The diff reveals a new ProjectSwitcher statusbar item was added to use-statusbar-items.tsx, allowing users to switch between projects within a profile's scope. Separately, package.json now declares pnpm 12.8.1 as the package manager, and the i18n types file contains status and remoteOverride translation keys around lines 2712-2717.

## Facts
- Added import of ProjectSwitcher from '@/app/chat/sidebar/project-dropdown-switcher' in use-statusbar-items.tsx
- Added new statusbar item with id 'project-switcher', lockedVisible: true, toggleLabel: copy.toggleProject, rendering ProjectSwitcher compact
- package.json gained a "packageManager" field set to "pnpm@12.8.1+sha512.f64ba907507f5ceafe06c8d38e6052d0179444580ec1279ddd5bfc11cb48aa8a2644b66598e07e761da84872a9fc57d5f902b87fa49d024198d558612aabbe45"
- grep in apps/desktop/src/i18n/types.ts located "status: {" at line 2712 and "remoteOverride: {" at line 2717
- Project switcher description: compact dropdown listing profile's projects; choosing one opens a fresh session at that project's root without touching current chats; "All projects" exits scope without opening anything

## Concepts
- git diff
- statusbar items
- ProjectSwitcher
- packageManager
- pnpm
- i18n types

## Files
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `package.json`
- `apps/desktop/src/i18n/types.ts`

_Importance: 5 · Confidence: 1_
