---
type: CommandRun
title: Inspected i18n projectSwitcher keys and gateway.ts exports
description: Hermes desktop app: ~/.hermes/hermes-agent/apps/desktop
resource: agentmemory://observation/obs_muo0nu27_b2b995baf110
tags: ["i18n translation keys", "gateway store exports", "secondary gateway lifecycle", "commandrun"]
timestamp: 2026-09-30T11:23:00.460257+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 5
confidence: 1
---
# Summary

Ran a grep to inspect the English i18n keys for the project switcher component and to list the exported API surface of the gateway store. This reveals the translation strings available for the project switcher UI and the full set of gateway management functions (primary connection, activation, secondary lifecycle) exposed by src/store/gateway.ts in the Hermes desktop app.

## Facts
- src/i18n/en.ts line 3348-3352 defines projectSwitcher with title 'Project', allProjects 'All projects', newProject 'New project…'
- src/store/gateway.ts exports SpawnPriority type and $gateway store plus functions: activeGatewayProfileKey, configureGatewayRegistry, emitLocalGatewayEvent, dispatchPrimaryServerRequest, setPrimaryGateway, setPrimaryGatewayConnectionId, dialedGatewayModeFor, setPrimaryGatewayConnection, isActivePrimary, gatewayActivationEpoch, activeGateway, pendingSessionReplay, activeGatewayConnectionId, liveSecondaryConnectionIds, reportPrimaryGatewayState, retainGatewayForRelay
- src/store/gateway.ts also exports secondary gateway lifecycle functions: SECONDARY_MIN_LIFETIME_MS constant, reconnectSecondaryGateways, openSecondaryCount, touchSecondaryGateways, parkSecondariesForRetiredBackend, pruneSecondaryGateways, closeLegacySecondaryGateways, closeSecondaryGateways, retireLocalProfileGateways, disposeSecondariesForConnection

## Concepts
- i18n translation keys
- gateway store exports
- secondary gateway lifecycle

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/store/gateway.ts`

_Importance: 5 · Confidence: 1_
