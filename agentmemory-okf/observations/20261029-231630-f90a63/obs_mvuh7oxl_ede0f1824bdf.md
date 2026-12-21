---
type: CommandRun
title: Agent roster IPC and registry WebSocket URL handlers
description: Inspection of Electron main process IPC handlers in apps/desktop/electron/main.ts
resource: agentmemory://observation/obs_mvuh7oxl_ede0f1824bdf
tags: ["Electron IPC", "agent roster", "desktop connections registry", "WebSocket URL minting", "OAuth single-use ticket", "managed SSH updates", "commandrun"]
timestamp: 2026-10-30T04:32:40.182016+00:00
source: agentmemory
session_id: 20261029_231630_f90a63
importance: 3
confidence: 1
---
# Summary

The grep inspected Electron main-process IPC code that builds the desktop agent roster and mints registry-scoped WebSocket URLs. It clarifies how the primary connection identity is used to prevent duplicate agent rows and how OAuth and local gateway backends are handled. This is relevant for understanding roster merging, remote desktop connections, and plugin gateway URL behavior.

## Facts
- grep found ipcMain.handle('hermes:agents:roster') at line 15125, which reads the desktop connections registry via readDesktopConnectionsRegistry() and enumerates sources via enumerateRegistryAgentSources(registry).
- The handler returns agents built by buildAgentRoster(enumerations, { primaryConnectionId: registry.primary }), plus primaryConnectionId and a sources array where each entry includes connectionId, label, kind, rosterSourceStatus({ profiles, error, needsSignIn }), and optional installId.
- A comment explains the active gateway owns the renderer profiles.list; agents reporting that connection are the same identities, so exposing the primary id lets the plugin merger annotate them in place and avoid duplicate rows from remote-only desktops, referencing issue #88344.
- Registry-scoped fresh WebSocket URL handling uses createRegistryGatewayWsUrlHandler with ensureBackend, ensureRegistryBackend, mintTicket: mintGatewayWsTicket, buildTicketUrl: buildGatewayWsUrlWithTicket, and rememberHeaders: rememberRemoteWsHeaders, providing a single-use ticket discipline for OAuth sources.
- hermes:gateway:ws-url-for ensures the backend for payload connectionId/profile and uses localGatewayDial with prepare localGatewayDials.prepare(baseUrl, ticket, event.sender.id) and forget forgetRegistryLocalGatewayDescriptor when connection.gatewayEndpoint exists; otherwise it calls registryGatewayWsUrlHandler.
- hermes:plugin:ws-url uses createPluginWsUrlHandler with ensureBackend, ensureRegistryBackend, forgetLocalGatewayDescriptor, forgetRegistryLocalGatewayDescriptor, launchHome: HERMES_HOME, and prepare: localGatewayDials.preparePlugin.
- A later transactional requestManagedSshUpdate function manages Desktop-managed SSH installs by gating new dials, draining exact Desktop-owned processes, running the launcher outside those serves, proving a correlated receipt, and restoring prior scopes.

## Concepts
- Electron IPC
- agent roster
- desktop connections registry
- WebSocket URL minting
- OAuth single-use ticket
- managed SSH updates

## Files
- `~/.hermes/hermes-agent/apps/desktop/electron/main.ts`

_Importance: 3 · Confidence: 1_
