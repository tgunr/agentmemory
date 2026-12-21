---
type: CommandRun
title: Desktop app navigation and tab definitions discovered
description: Searched ~/.hermes/hermes-agent/apps/desktop/src for left-rail/nav-rail and tab list references
resource: agentmemory://observation/obs_msg5724v_7d47b2e95dca
tags: ["left rail navigation", "desktop app tab structure", "React session management", "commandrun"]
timestamp: 2026-08-05T13:48:21.682824+00:00
source: agentmemory
session_id: 20260805_083703_22c4bd
importance: 5
confidence: 1
---
# Summary

Ran grep searches in the desktop app source to locate left rail/navigation tab definitions and the actual tab list (Sessions/Tasks/Cron/Kanban). Identified key navigation files and where session/tab logic lives across command-center, settings, artifacts, and chat sidebar. This maps the navigation architecture for potential left-rail modifications.

## Facts
- Left rail/nav candidates found: app/routes.ts, app/chat/sidebar/index.tsx, plugins/kanban/plugin.tsx, components/ui/dropdown-menu.tsx, sdk/index.ts
- Session/Task/Cron/Kanban tab references located in app/command-center/index.tsx, app/settings/index.tsx, app/settings/sessions-settings.tsx, app/session-switcher.tsx, app/artifacts/index.tsx, app/chat/sidebar/index.tsx
- Command-center uses Sessions tab with conditional data subscription via useMemo and useStoreSelector
- Chat sidebar imports $sidebarCronOpen, setSidebarCronOpen, fetchProjectSessions, $cronSessions, $messagingSessions
- SessionsSettings component manages local session state with listAllProfileSessions and untombstoneSessions

## Concepts
- left rail navigation
- desktop app tab structure
- React session management

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/app/routes.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/index.tsx`
- `~/.hermes/hermes-agent/apps/desktop/src/plugins/kanban/plugin.tsx`
- `~/.hermes/hermes-agent/apps/desktop/src/app/command-center/index.tsx`
- `~/.hermes/hermes-agent/apps/desktop/src/app/settings/sessions-settings.tsx`
- `~/.hermes/hermes-agent/apps/desktop/src/app/session-switcher.tsx`
- `~/.hermes/hermes-agent/apps/desktop/src/app/artifacts/index.tsx`

_Importance: 5 · Confidence: 1_
