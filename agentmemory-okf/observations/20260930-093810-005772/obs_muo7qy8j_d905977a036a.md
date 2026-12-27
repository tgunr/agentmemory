---
type: FileRead
title: Read use-statusbar-items.tsx hook
description: Post-tool call observation for status bar items hook in Hermes desktop app
resource: agentmemory://observation/obs_muo7qy8j_d905977a036a
tags: ["React hooks", "statusbar UI", "nanostores", "desktop shell", "fileread"]
timestamp: 2026-09-30T14:41:23.149458+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 4
confidence: 1
---
# Summary

Read the use-statusbar-items.tsx hook file which implements the status bar for the Hermes desktop shell. The file aggregates multiple status indicators (connection, profile, project, context usage, system resources, approval mode, updates) and imports from numerous nanostore modules and UI components. Content was truncated, so the full implementation is not captured.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx
- File defines status bar items using React hooks, nanostores, and react-router
- Imports include ConnectionSwitcher, ProfileSwitcher, ProjectSwitcher, ContextMeterDetail, ContextUsagePanel, GatewayMenuPanel
- Uses stores: $activeSessionId, $busy, $connection, $currentCwd, $currentUsage, $sessions, $sessionStartedAt, $focusedRuntimeId, $sessionTiles, $statusbarHiddenIds, $subagentsBySession, $gatewayRestarting, $backendUpdateStatus, $desktopVersion, $activeGatewayProfile, $projectTree
- Defines EMPTY_USAGE constant and StatusbarItemsOptions interface (agentsOpen, chatOpen, commandCenterOpen partially visible)
- File content was truncated after line 92

## Concepts
- React hooks
- statusbar UI
- nanostores
- desktop shell

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 4 · Confidence: 1_
