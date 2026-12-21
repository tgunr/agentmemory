---
type: FileRead
title: Inspected desktop app routes.ts and contrib hooks structure
description: Reading hermes-agent desktop routing definitions and plugin hook wiring
resource: agentmemory://observation/obs_mvzffzok_9a95d08c1a8b
tags: ["nanostores atoms", "client-side routing", "plugin contribution registry", "contributed routes", "AppView / AppRoute types", "route reservation and session-id parsing", "desktop app integrations", "fileread"]
timestamp: 2026-11-02T15:41:59.008915+00:00
source: agentmemory
session_id: local-963de24bf52e42184aef3b00f56239d39578dd7fd1e8786ad97c80a9aef0de4e
importance: 5
confidence: 1
---
# Summary

The agent inspected the desktop app's routing layer in hermes-agent to understand how app views versus plugin-contributed routes are modeled. The key finding is the 'extension' AppView, introduced because contributed paths were being mistaken for chat/session routes, plus the ROUTES_AREA registry contribution mechanism with reserved paths and the $routesVersion atom for title re-sync. A second command probing contrib/hooks and use-desktop-integrations.ts was run but its output was truncated.

## Facts
- Ran two terminal commands via execute_code: sed -n 1,120p of apps/desktop/src/app/routes.ts, and ls of apps/desktop/src/app/contrib/hooks/ plus grep for 'chat' in use-desktop-integrations.ts
- routes.ts imports atom/onMount from nanostores, ReactNode from react, noteActiveTreeGroup/revealTreePane from @/components/pane-shell/tree/store, registry from @/contrib/registry, Contribution from @/contrib/types, InterfaceTier from @/store/interface-mode
- Route constants: SESSION_ROUTE_PREFIX and NEW_CHAT_ROUTE = '/', '/settings', '/command-center', '/session-import', '/capabilities', '/messaging', '/webhooks', '/artifacts', '/cron', '/profiles', '/agents', '/starmap'
- AppView union includes 'extension' to distinguish contributed plugin full pages from chat; comment notes contributed paths previously fell through appViewForPath's 'chat' default, leaving a session highlighted in sidebar and session-title dropdown in titlebar while a plugin page showed
- APP_ROUTES array maps AppRouteId/AppRoute {id, path, view} as const satisfies readonly AppRoute[]; APP_VIEW_BY_PATH Map and RESERVED_PATHS Set derived from it
- Contributed routes use registry area ROUTES_AREA = 'routes'; RouteContribution has data.path (absolute, one segment, no params); plugin mounts a FULL PAGE in workspace pane via render, navigates with host.navigate(path)
- Contributed paths are reserved like APP_ROUTES so the session-id parser doesn't mistake them for session routes
- $routesVersion is a nanostores atom bumped when the routes area mutates, for non-React consumers (paneMirror titles) to re-sync tab title; subscribes to registry only while listened to
- Second command output (contrib/hooks listing and grep) was truncated in the captured output

## Concepts
- nanostores atoms
- client-side routing
- plugin contribution registry
- contributed routes
- AppView / AppRoute types
- route reservation and session-id parsing
- desktop app integrations

## Files
- `apps/desktop/src/app/routes.ts`
- `apps/desktop/src/app/contrib/hooks/`
- `apps/desktop/src/app/contrib/hooks/use-desktop-integrations.ts`
- `@/contrib/registry`
- `@/contrib/types`
- `@/store/interface-mode`
- `@/components/pane-shell/tree/store`

_Importance: 5 · Confidence: 1_
