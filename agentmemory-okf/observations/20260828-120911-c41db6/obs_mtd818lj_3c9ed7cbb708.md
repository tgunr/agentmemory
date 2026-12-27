---
type: Search
title: Searched TypeScript files for connections registry patterns
description: Searched desktop app src for list(), setConnectionsRegistrySource, and connections: [ patterns
resource: agentmemory://observation/obs_mtd818lj_3c9ed7cbb708
tags: ["TypeScript connections registry", "desktop app connections", "test mocking", "search"]
timestamp: 2026-08-28T17:24:12.869040+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 3
confidence: 1
---
# Summary

Searched the desktop app TypeScript source for references to connections registry patterns including list() declarations, async list, setConnectionsRegistrySource, and connections array initialization. Found 63 matches across multiple test files that mock or set up desktop connections (local, homelab, work-vps). Results were truncated, suggesting more matches exist beyond the first 40.

## Facts
- Tool: search_files, path: /Users/davec/.hermes/hermes-agent/apps/desktop/src, file_glob: *.ts
- Pattern matched: list()\s*\{|async list|setConnectionsRegistrySource|connections:\s*\[
- Total count: 63 matches, results truncated
- Matched files include: store/session-request-router.test.ts, sdk/index.test.ts, store/connections.test.ts, app/contrib/session-rpc-dispatcher.test.ts
- session-request-router.test.ts uses $connectionsRegistry.set({ connections: [{ id: 'local' }] })
- sdk/index.test.ts stubs bridge returning connections: [connection('local', 'This Mac'), connection('homelab', 'Homelab')]
- connections.test.ts defines DesktopConnectionsRegistry with local, homelab, work-vps connections
- session-rpc-dispatcher.test.ts sets gatewayMocks.activeConnectionId = 'local'

## Concepts
- TypeScript connections registry
- desktop app connections
- test mocking

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/session-request-router.test.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/sdk/index.test.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/connections.test.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/contrib/session-rpc-dispatcher.test.ts`

_Importance: 3 · Confidence: 1_
