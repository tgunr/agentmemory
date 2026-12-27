---
type: CommandRun
title: Explored TypeScript interfaces and session store in Hermes desktop app
description: Ran grep and sed commands to locate DesktopConnectionsRegistry, SidebarProjectTree, and HermesConnection definitions
resource: agentmemory://observation/obs_muo3bqym_1d32a07908bd
tags: ["TypeScript interfaces", "Zustand atoms", "desktop connections registry", "session store", "commandrun"]
timestamp: 2026-09-30T12:37:35.420386+00:00
source: agentmemory
session_id: 20260930_072826_2d5a05
importance: 3
confidence: 1
---
# Summary

Executed a terminal command to investigate code structure in the Hermes desktop application, locating key TypeScript interface definitions and session store atoms. Found DesktopConnectionsRegistry in global.d.ts, SidebarProjectTree usage in the sidebar component, and session-related state atoms in session.ts including $connection and $cronSessions.

## Facts
- DesktopConnectionsRegistry interface is defined in src/global.d.ts at line 1111
- SidebarProjectTree type is referenced in src/app/chat/sidebar/index.tsx at lines 175, 1021, and 1087
- src/store/session.ts contains $connection atom typed as HermesConnection | null, and $cronSessions atom typed as SessionInfo[]
- Session store patch functions include setSessions, setCronSessions, setMessagingSessions, setUnlistedSessionOwnerRows

## Concepts
- TypeScript interfaces
- Zustand atoms
- desktop connections registry
- session store

## Files
- `src/global.d.ts`
- `src/app/chat/sidebar/index.tsx`
- `src/store/session.ts`

_Importance: 3 · Confidence: 1_
