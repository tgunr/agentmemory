---
type: FileRead
title: Read desktop app route definitions and constants
description: Inspected ~/.hermes/hermes-agent/apps/desktop/src/app/routes.ts to understand routing and contributed-page handling
resource: agentmemory://observation/obs_mxubi997_702f456b38ab
tags: ["Nano Stores", "React routing", "app route registry", "plugin/extension routes", "route-owner helpers", "fileread"]
timestamp: 2026-12-19T11:12:20.059245+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 5
confidence: 1
---
# Summary

The agent inspected the desktop app's central routes module to verify how top-level pages and contributed plugin pages are mapped. The key finding is that 'extension' must be a separate AppView so plugin full pages do not inherit chat-specific sidebar/titlebar behavior.

## Facts
- File defines route path constants: SESSION_ROUTE_PREFIX '/', SETTINGS_ROUTE '/settings', COMMAND_CENTER_ROUTE '/command-center', SESSION_IMPORT_ROUTE '/session-import', CONNECTIONS_ROUTE '/connections', CAPABILITIES_ROUTE '/capabilities', MESSAGING_ROUTE '/messaging', WEBHOOKS_ROUTE '/webhooks', ARTIFACTS_ROUTE '/artifacts', CRON_ROUTE '/cron', INBOX_ROUTE '/inbox', PROFILES_ROUTE '/profiles', AGENTS_ROUTE '/agents', STARMAP_ROUTE '/starmap', DESIGN_SYSTEM_ROUTE '/design-system'.
- AppView includes a distinct 'extension' view for contributed plugin full pages at their own route, explicitly not chat; a comment notes missing this caused contributed paths to fall through the 'chat' default, keeping sidebar session highlighting and session-title dropdown active on plugin pages.
- AppRouteId values are session-import, agents, artifacts, capabilities, command-center, connections, cron, design-system, inbox, messaging, new, profiles, settings, starmap, and webhooks.
- APP_ROUTES is a const array of id/path/view entries for session-import, new, settings, command-center, connections, capabilities, messaging, webhooks, artifacts, cron, inbox, profiles, agents, starmap, and design-system, constrained with satisfies readonly AppRoute[].
- The file builds APP_VIEW_BY_PATH by mapping each APP_ROUTES path to its view, then defines RESERVED_PATHS as a ReadonlySet; output was truncated immediately after that set declaration.
- Imports include Nano Stores atom/onMount, ReactNode type, pane-shell tree store helpers noteActiveTreeGroup/revealTreePane, contrib registry/types, route-owner exports NEW_CHAT_ROUTE/ParsedSessionRouteOwner/routePathname/SessionRouteOwner/sessionRouteOwner, and InterfaceTier.

## Concepts
- Nano Stores
- React routing
- app route registry
- plugin/extension routes
- route-owner helpers

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/app/routes.ts`

_Importance: 5 · Confidence: 1_
