---
type: FileRead
title: Read wiring.tsx lines 720-799
description: Hermes desktop app contrib wiring module
resource: agentmemory://observation/obs_ms686te2_d90aeeb635dc
tags: ["React hooks (useEffect, useCallback, useBackgroundSync, useDesktopIntegrations)", "gateway state management", "session pinning with lineage-root IDs", "desktop app wiring / contrib module", "fileread"]
timestamp: 2026-07-29T15:14:27.527304+00:00
source: agentmemory
session_id: 20260729_083331_2ab38b
importance: 5
confidence: 1
---
# Summary

Read a section of wiring.tsx that wires together gateway lifecycle, background sync, desktop integrations, and session pinning in the Hermes desktop app. The code shows useEffect for wake-word arming on gateway open, useBackgroundSync for keeping app data live, useDesktopIntegrations for OS/electron cross-window features, and a pin toggle that uses durable lineage-root IDs.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/contrib/wiring.tsx, 1092 total lines, 41275 bytes
- Read offset 720-799 (80 lines), truncated with hint to use offset=800 to continue
- Lines 722-727: gatewayRef set via onGatewayReady callback; refreshHermesConfig and refreshSessions passed as deps
- Lines 729-735: useEffect arms wake word via armWakeWord(requestGateway) when gatewayState === 'open'
- Lines 739-741: activeIsMessaging derived from selectedStoredSessionId and messaging session source match
- Lines 745-758: useBackgroundSync called with activeGatewayProfile, activeIsMessaging, activeSessionId, freshDraftReady, gatewayState, and multiple refresh functions plus requestGateway
- Lines 765-774: useDesktopIntegrations called with chatOpen, previewTarget presence, location pathname, navigate, refreshSessions, resumeExhaustedSessionId, routedSessionId, runtimeIdByStoredSessionIdRef
- Lines 778-793: toggleSelectedPin callback pins/unpins selected session via sessionPinId lineage-root id for durability across auto-compression
- Lines 795-800: comment describes new-session tab creation (listed: false, Cursor-style, no sidebar pollution until first message persists)

## Concepts
- React hooks (useEffect, useCallback, useBackgroundSync, useDesktopIntegrations)
- gateway state management
- session pinning with lineage-root IDs
- desktop app wiring / contrib module

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/contrib/wiring.tsx`

_Importance: 5 · Confidence: 1_
