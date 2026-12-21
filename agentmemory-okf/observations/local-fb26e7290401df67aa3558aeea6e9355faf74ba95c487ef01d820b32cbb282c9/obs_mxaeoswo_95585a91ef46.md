---
type: FileRead
title: Read desktop status bar hook lines 320-379
description: use-statusbar-items.tsx in the Hermes desktop app shell
resource: agentmemory://observation/obs_mxaeoswo_95585a91ef46
tags: ["React hooks", "status bar UI", "workspace and project state", "context usage breakdown", "session timer", "fileread"]
timestamp: 2026-12-05T12:46:00.792147+00:00
source: agentmemory
session_id: local-fb26e7290401df67aa3558aeea6e9355faf74ba95c487ef01d820b32cbb282c9
importance: 2
confidence: 1
---
# Summary

A partial read of the desktop app's status bar hook revealed how it resolves the current cwd, project, workspace change action, session timer, and context-usage breakdown. The code keeps the status bar consistent with sidebar project scope and estimates context usage for resumed sessions until backend occupancy is available. This helps maintain UI behavior around workspace switching and context readout.

## Facts
- Read /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx with offset 320 and limit 60; output covered lines 320-379 of 920 total lines, file size 37961 bytes, and was truncated.
- currentCwd is derived from focused state when liveCwdBelongsToFocus, then focusedRowCwd, then primaryCwd when primaryFocused, trimmed; it drives workspace and project labels.
- projectTree comes from useStore($projectTree), and projectName is memoized via projectNameForCwd(currentCwd) with dependencies [currentCwd, projectTree], falling back to the cwd leaf when no named project exists.
- activeProjectId and projectScope come from stores; currentProjectId is activeProjectId when projectScope is ALL_PROJECTS, otherwise projectScope, and currentProject is looked up by id in projectTree.
- changeWorkspaceItem is created by useChangeWorkspaceItem(changeSessionCwd, currentCwd, busy, and an object containing focusedRowConnectionId, focusedRuntimeId, and primaryFocused).
- sessionStartedAt uses resolveSessionTimerSince with focusedStoredSessionId, primaryFocused, primarySessionStartedAt, tileSessionFocusStartedAt as tileFocus, and focusedRuntimeStartedAt as fallbackRuntimeStartedAt.
- contextItemHidden checks whether $statusbarHiddenIds includes 'context-usage'; contextBreakdown and contextBreakdownLoading come from useContextBreakdown with busy, enabled !contextItemHidden, requestGateway, and activeSessionId.
- useCompactConversation is called with busy and activeSessionId; comments explain that resumed sessions lack backend-measured occupancy, so context usage is estimated from the live prompt and transcript via the same read-only RPC used by the popover when the gauge is enabled.

## Concepts
- React hooks
- status bar UI
- workspace and project state
- context usage breakdown
- session timer

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 2 · Confidence: 1_
