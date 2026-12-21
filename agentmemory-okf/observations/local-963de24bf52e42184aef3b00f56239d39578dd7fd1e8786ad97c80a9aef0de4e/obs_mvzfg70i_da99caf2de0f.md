---
type: FileRead
title: Explored desktop routes.ts and CLI docs for session routes
description: Batch terminal run inspecting session/workspace routing plus resume/session-id CLI doc entries
resource: agentmemory://observation/obs_mvzfg70i_da99caf2de0f
tags: ["desktop app routing", "session route", "workspace pane", "routeSessionId", "session-state synchronization", "hermes-agent", "CLI documentation", "路由与工作区面板", "fileread"]
timestamp: 2026-11-02T15:42:08.506181+00:00
source: agentmemory
session_id: local-963de24bf52e42184aef3b00f56239d39578dd7fd1e8786ad97c80a9aef0de4e
importance: 3
confidence: 1
---
# Summary

A batched terminal exploration read lines 200-300 of the desktop app's routes.ts, grepped the CLI command docs for resume/session-id, and checked host info (sw_vers). The output reveals the route-as-source-of-truth routing design: routeSessionId/primaryRouteSelectedSessionId derive chat session identity from the URL, and syncWorkspaceRoute fronts the workspace pane whenever a non-chat full page route is active. This matters for understanding how session switching and workspace page navigation stay consistent in the desktop app.

## Facts
- apps/desktop/src/app/routes.ts defines isNewChatRoute, routeSessionId, primaryRouteSelectedSessionId, sessionRoute, appViewForPath, isWorkspacePageRoute, syncWorkspaceRoute, revealWorkspacePane, $workspaceIsPage atom, and WORKSPACE_PAGE_HEADER_AREA ('workspace.pageHeader').
- routeSessionId returns null when path doesn't start with SESSION_ROUTE_PREFIX, is in RESERVED_PATHS, is contributed, or when the id after the prefix is empty or contains '/'; otherwise decodeURIComponent(id).
- primaryRouteSelectedSessionId: new-chat route returns null (never falls back to stale store selection, issue #59305); non-chat routes pass storeSelectedSessionId through; otherwise route session id ?? store selection.
- sessionRoute(sessionId) encodes the id with encodeURIComponent after SESSION_ROUTE_PREFIX.
- appViewForPath returns 'chat' for new-chat or session routes, 'extension' for contributed paths, else APP_VIEW_BY_PATH lookup defaulting to 'chat'.
- isWorkspacePageRoute is true when the view is not 'chat' and not an overlay view (overlays float over the workspace).
- $workspaceIsPage is an atom published by the wiring owning router location; workspace pane contribution mirrors it as headerVeto.
- syncWorkspaceRoute mirrors isWorkspacePageRoute into $workspaceIsPage and front the pane via revealWorkspacePane (noteActiveTreeGroup(null); revealTreePane('workspace')) when it becomes a page; fixes #72602 where a parked session tile made navigation appear dead.
- Grep of website/docs/reference/cli-commands.md for 'resume' and 'session-id|session_id' was executed (output truncated); hostname and sw_vers -productVersion also run.

## Concepts
- desktop app routing
- session route
- workspace pane
- routeSessionId
- session-state synchronization
- hermes-agent
- CLI documentation
- 路由与工作区面板

## Files
- `apps/desktop/src/app/routes.ts`
- `website/docs/reference/cli-commands.md`

_Importance: 3 · Confidence: 1_
