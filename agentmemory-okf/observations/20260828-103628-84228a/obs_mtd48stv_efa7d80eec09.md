---
type: Search
title: Search for connection registry usage across desktop app
description: 30 matches found in plugin.js, connections.ts, window-connection-route.ts, and connection-registry.test.ts
resource: agentmemory://observation/obs_mtd48stv_efa7d80eec09
tags: ["connection registry", "Electron desktop app", "TypeScript", "plugin integration", "unit test assertions", "search"]
timestamp: 2026-08-28T15:38:07.217011+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 4
confidence: 1
---
# Summary

A codebase search traced how the desktop app exposes and consumes its connection registry. The matches show the registry is referenced in plugin logic, a Zustand-like store, an Electron window routing path, and extensive tests covering connection kinds and mutation. This helps locate the canonical connection model before making changes.

## Facts
- Search pattern covered connections.list, buildConnectionsRegistry, registry.connections, and registerConnection within /Users/davec/.hermes/hermes-agent/apps/desktop and returned 30 matches.
- src/plugins/hermes-bots/plugin.js line 15874 builds a Set from registry.connections ids by trimming string values and filtering empty entries.
- src/store/connections.ts line 220 checks whether any registry.connections entry has an id equal to registry.lastUsed.
- electron/window-connection-route.ts line 34 finds the connection in registry.connections by route.connectionId.
- electron/connection-registry.test.ts contains numerous assertions using registry.connections.find by id or kind, including kind values local, remote, ssh, and cloud, plus length checks of 1, 2, and 4.
- Tests also inspect token shape { v: 1 }, port 2222, registry.primary, and registry.lastUsed behavior.

## Concepts
- connection registry
- Electron desktop app
- TypeScript
- plugin integration
- unit test assertions

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/plugins/hermes-bots/plugin.js`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/connections.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/window-connection-route.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/connection-registry.test.ts`

_Importance: 4 · Confidence: 1_
