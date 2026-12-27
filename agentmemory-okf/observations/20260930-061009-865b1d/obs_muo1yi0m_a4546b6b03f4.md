---
type: CommandRun
title: Inspect project tree store and status bar ProjectSwitcher wiring
description: Grep in hermes-agent desktop app for project tree loading/error state and status bar item registration
resource: agentmemory://observation/obs_muo1yi0m_a4546b6b03f4
tags: ["grep shell escaping / trailing backslash error", "project tree loading and error state", "status bar item registration", "React component wiring", "TypeScript interfaces", "commandrun"]
timestamp: 2026-09-30T11:59:17.683441+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 3
confidence: 1
---
# Summary

An exploratory grep was run to locate project tree loading/error state and the ProjectSwitcher status bar integration. The ProjectSwitcher status bar item was confirmed, but the store state lookup failed due to a shell quoting/escaping error, so that part remains unknown. Directory listing shows the sidebar project components and their tests available for follow-up.

## Facts
- First grep for projectTreeLoading/projectTreeError in src/store/projects.ts failed with "grep: trailing backslash" due to shell-escaped pattern, so those store state names were not verified.
- src/app/shell/hooks/use-statusbar-items.tsx line 7 imports ProjectSwitcher from '@/app/chat/sidebar/project-dropdown-switcher'.
- Same file registers status bar item id 'project-switcher' at lines 506-507 with render returning <ProjectSwitcher compact />.
- Grep for "interface SidebarProjectTree"/"export interface SidebarProject" in src/app/chat/sidebar/projects/sidebar-project-tree.ts produced no output (file may not exist or lacks those declarations).
- src/app/chat/sidebar/projects/ contains base-branch-picker.tsx, entered-content.tsx, index.ts, model.ts, overview-row.tsx, project-appearance.tsx, project-menu.tsx, workspace-group.tsx, workspace-groups.ts, workspace-header.tsx, worktree-dialog.tsx plus matching test files.

## Concepts
- grep shell escaping / trailing backslash error
- project tree loading and error state
- status bar item registration
- React component wiring
- TypeScript interfaces

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/store/projects.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/sidebar-project-tree.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/`

_Importance: 3 · Confidence: 1_
