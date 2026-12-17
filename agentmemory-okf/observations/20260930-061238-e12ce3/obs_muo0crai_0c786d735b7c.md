---
type: CommandRun
title: Git commit: project switcher in status bar
description: Committing desktop project switcher feature
resource: agentmemory://observation/obs_muo0crai_0c786d735b7c
tags: ["project switching", "status bar", "i18n", "desktop app development", "commandrun"]
timestamp: 2026-09-30T11:14:23.655893+00:00
source: agentmemory
session_id: 20260930_061238_e12ce3
importance: 5
confidence: 1
---
# Summary

The developer committed a new feature that adds a project switcher to the desktop status bar. This allows users to quickly jump to a different project root while preserving current chat sessions.

## Facts
- Commit hash: 1885b3b5b1
- Added project-dropdown-switcher.tsx to allow switching projects via the status bar
- The switcher uses the same $projectTree used by the sidebar
- Feature is hidden in 'All-profiles' view
- 5 files modified with 186 insertions

## Concepts
- project switching
- status bar
- i18n
- desktop app development

## Files
- `apps/desktop/src/app/chat/sidebar/project-dropdown-switcher.tsx`
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `apps/desktop/src/i18n/en.ts`
- `apps/desktop/src/i18n/types.ts`
- `locales/_keys.desktop.json`

_Importance: 5 · Confidence: 1_
