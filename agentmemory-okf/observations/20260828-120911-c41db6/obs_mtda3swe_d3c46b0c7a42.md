---
type: FileRead
title: Read gateway.ts: ensureGatewayForAgent and ensureGatewayForProfile
description: Lines 1300-1407 of apps/desktop/src/store/gateway.ts
resource: agentmemory://observation/obs_mtda3swe_d3c46b0c7a42
tags: ["gateway activation", "secondary gateway", "registry connection", "prune lease", "AbortSignal", "fileread"]
timestamp: 2026-08-28T18:22:11.723307+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

Read a portion of the desktop gateway store covering activation logic for both agent-scoped registry connections and profile-scoped gateways. Shows secondary entry lifecycle, prune-lease handling during dial, abort handling, and activation gating to prevent publishing on transient dial failures.

## Facts
- ensureGatewayForAgent(connectionId, profile, { signal }) returns Promise<boolean> indicating whether activation succeeded.
- If scope is primary or isPrimaryRegistryRoute, delegates to ensureGatewayForProfile(profile) and returns !signal.aborted.
- Otherwise requires window.hermesDesktop.getConnectionFor; throws if unavailable.
- Creates/reuses a secondary entry, sets retained=true, wantOpen=true, and activationLeaseUntil = now + ACTIVATION_LEASE_MS.
- Opens the secondary if not open, catching errors to scheduleReconnect.
- Releases prune lease (activationLeaseUntil=0) after dial settles.
- On signal abort returns false without publishing.
- Activation requires wantOpen, entry still registered, Boolean(entry.connection), isOpen(entry.gateway), and applyActive(scope, activationEpoch).
- On successful activation publishes active connection.
- ensureGatewayForProfile(profile) makes profile the active gateway, no-op fast path for primary profile.
- Shared primary route case activates primary profile instead of dialing duplicate socket.
- Otherwise creates/reuses secondary entry keyed by normKey(profile).

## Concepts
- gateway activation
- secondary gateway
- registry connection
- prune lease
- AbortSignal

## Files
- `apps/desktop/src/store/gateway.ts`

_Importance: 5 · Confidence: 1_
