---
type: CommandRun
title: Inspected status bar and session context rail source
description: Read-only inspection in apps/desktop for status bar visibility and session context behavior
resource: agentmemory://observation/obs_mv2qf3h5_1efd9967494b
tags: ["status bar items", "session context rail", "Nano Stores", "React hooks", "statusbar preferences", "i18n accessibility labels", "commandrun"]
timestamp: 2026-10-10T18:32:49.238435+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 3
confidence: 1
---
# Summary

An agent inspected the desktop status bar implementation and session context rail to understand status bar item composition and visibility preferences. The source reads were useful for locating status bar item dependencies, but the preference constant definitions were not visible due to truncated output.

## Facts
- Command ran from /Users/davec/.hermes/hermes-agent and cd'ed into ~/.hermes/hermes-agent/apps/desktop.
- Read src/app/shell/hooks/use-statusbar-items.tsx lines 1-55, covering imports for status bar items, context usage, gateway menu, terminal pane reveal, file actions, free-tier and gateway stores.
- Read src/app/shell/session-context-rail.tsx lines 150-210, showing SessionContextRail state and reads of $sessionContext, $showAllProfiles, $activeGatewayProfile, $profiles, $profileColors, $profileOrder, $connectionsRegistry, $activeConnectionId, $pendingConnectionId, $projectTree, and $projectScope.
- SessionContextRail computes activeProfile by matching normalized profile names to the gateway profile and passes profileDisplayName only when not all profiles are shown; it calls sessionContextFields and builds accessible labels with roles.
- The command also grepped STATUSBAR_HIDDEN_BY_DEFAULT and lockedVisible in src/store/statusbar-prefs.ts and read lines 31-60, but the output was truncated before those preference details appeared.

## Concepts
- status bar items
- session context rail
- Nano Stores
- React hooks
- statusbar preferences
- i18n accessibility labels

## Files
- `src/app/shell/hooks/use-statusbar-items.tsx`
- `src/app/shell/session-context-rail.tsx`
- `src/store/statusbar-prefs.ts`

_Importance: 3 · Confidence: 1_
