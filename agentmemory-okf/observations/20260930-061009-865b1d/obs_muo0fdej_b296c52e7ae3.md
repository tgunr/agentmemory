---
type: FileRead
title: Read desktop Projects store implementation
description: Inspected nanostores atoms and state flow for per-profile projects
resource: agentmemory://observation/obs_muo0fdej_b296c52e7ae3
tags: ["nanostores atoms", "computed state", "Projects state management", "JSON-RPC compatibility probing", "sidebar project tree", "per-profile workspaces", "project ownership resolution", "fileread"]
timestamp: 2026-09-30T11:16:25.624019+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 3
confidence: 1
---
# Summary

The observation documents the desktop Projects store, which caches gateway-backed project data in nanostores atoms for the renderer. It establishes that the gateway's projects.* JSON-RPC surface and projects.tree are the authoritative source for project membership and ownership, with backend compatibility probing and lazy session loading. This matters because sidebar session classification and project scoping must align with backend-resolved ownership rather than local cwd-derived assumptions.

## Facts
- File is ~/.hermes/hermes-agent/apps/desktop/src/store/projects.ts, read via sed lines 1-120; output was truncated.
- Projects are first-class, per-profile, named multi-folder workspaces backed by the live gateway's projects.* JSON-RPC methods wrapping the per-profile projects.db store.
- Exports $projects as atom<ProjectInfo[]> and $activeProjectId as atom<null | string>.
- Exports $projectTree as atom<SidebarProjectTree[]>, $projectTreeLoading as atom(false), and $projectOwnerBySessionId computed from $projectTree using projectOwnerBySessionId.
- Sidebar membership comes from the gateway project -> repo -> lane tree served by projects.tree; per-project session rows are fetched lazily via fetchProjectSessions, and desktop no longer derives membership.
- Exports $projectsRpcAvailable atom<boolean | null>, initially null until first probe, set true on RPC success and false when isMissingRpcMethod detects an older backend.
- Exports $reposScanning atom(false) for disk scan activity.
- Imports include @tanstack/react-query replaceEqualDeep, nanostores atom/computed, gateway, profile, session, sidebar workspace-groups, desktop-fs, desktop-git, and i18n utilities.
- enterProject is defined to scope the sidebar and set active project best-effort without opening a session, but its body was truncated.

## Concepts
- nanostores atoms
- computed state
- Projects state management
- JSON-RPC compatibility probing
- sidebar project tree
- per-profile workspaces
- project ownership resolution

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/store/projects.ts`

_Importance: 3 · Confidence: 1_
