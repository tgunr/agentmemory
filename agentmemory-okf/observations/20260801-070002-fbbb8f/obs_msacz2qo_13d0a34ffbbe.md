---
type: discovery
title: Sidebar project scoping root cause: $projectScope vs $activeProjectId
description: Skill hermes-sidebar-project-scoping documents why clicking CNC jumps to Running Horses and how to fix it
resource: agentmemory://observation/obs_msacz2qo_13d0a34ffbbe
tags: ["sidebar project scoping", "$projectScope vs $activeProjectId", "longest-prefix path matching", "session.info event handling", "desktop app debugging", "discovery"]
timestamp: 2026-08-01T12:39:29.138725+00:00
source: agentmemory
session_id: 20260801_070002_fbbb8f
importance: 6
confidence: 1
---
# Summary

A skill was loaded documenting a desktop sidebar bug where selecting the CNC project switches scope to its Running Horses sub-project. The diagnosis identifies a scope comparison against the transient $projectStore value rather than the persistent active project, creating a race that can overwrite the active project. The recommended fix is to compare against $activeProjectId instead.

## Facts
- Clicking project "CNC" in the sidebar causes "Running Horses" sub-project to pop to the top and the status bar cwd to switch to Running Horses instead of staying on CNC; same happens with "Add new session".
- Root cause: followActiveSessionCwd compares the resolved projectId against $projectScope (transient, UI-driven scope) instead of $activeProjectId (backend-synced, persistent).
- Race: when $projectScope is momentarily null (rendering gap or prior scope clear), projectId !== null is true, so enterProject(Running Horses) fires and overwrites active_id.
- projectIdForCwd uses longest-prefix matching via underPath(folder.path, cwd); underPath('/Volumes/projects/CNC', '/Volumes/projects/CNC') is true and CNC root resolves to CNC, not Running Horses, since CNC is the parent not a child.
- Suggested fix: change the condition from projectId !== $projectScope.get() to projectId !== $activeProjectId.get().
- Related data flow: sidebar click calls onEnterProject which runs syncProjectCwd then enterProject ($projectScope.set plus setActiveProject writing to projects.db); new sessions call onNewSessionInWorkspace(null) then startWorkspaceSession with resolveNewSessionCwd reading $projectScope.
- session.info gateway event handler calls followActiveSessionCwd(cwd), which refreshes tree/projects/sessions and may call enterProject when the cwd maps to a different project.

## Concepts
- sidebar project scoping
- $projectScope vs $activeProjectId
- longest-prefix path matching
- session.info event handling
- desktop app debugging

## Files
- `apps/desktop/src/store/projects.ts`
- `apps/desktop/src/app/session/hooks/use-message-stream/gateway-event.ts`
- `apps/desktop/src/app/contrib/wiring.tsx`
- `apps/desktop/src/app/chat/sidebar/index.tsx`
- `tui_gateway/project_tree.py`

_Importance: 6 · Confidence: 1_
