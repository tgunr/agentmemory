---
type: FileRead
title: Read desktop integrations hook lines 430-510
description: use-desktop-integrations.ts: plugin notification activation and hermes:// deep-link routing
resource: agentmemory://observation/obs_mxuahsjh_11e68bc9e2f4
tags: ["React hooks useEffect cleanup unsubscribe", "desktop app IPC integration window.hermesDesktop", "deep link routing hermes:// scheme", "plugin notification actions", "MCP install flow confirmation", "TypeScript", "fileread"]
timestamp: 2026-12-19T10:43:58.781418+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 2
confidence: 1
---
# Summary

The read captured the tail of the desktop integrations React hook, covering plugin notification activation and deep-link routing. The code enforces explicit confirmation for MCP/plugin/skill installs and resolves hermes:// paths at the IPC boundary, making it relevant for understanding desktop navigation and install flows.

## Facts
- Read file /home/davec/.hermes/hermes-agent/apps/desktop/src/app/contrib/hooks/use-desktop-integrations.ts with offset 430 and limit 80; status ok, no error.
- Lines 430-460 register a useEffect on window.hermesDesktop.onNotificationActivate that handles plugin OS notification payloads, calling invokePluginNotifyAction for actionId or invokePluginNotifyActivate otherwise, then navigate via resolveHermesOpenPath when payload.activate is present, and clears handlers with clearPluginNotifyHandlers.
- Comment describes activation as user-driven (click) offer-not-hijack and notes paths share hermes://index-network/intent/1 vocabulary with deep links.
- Lines 462-471 document hermes:// deep-link semantics: mcp/install triggers pending MCP install with explicit confirm and never auto-install; plugin/install?catalog= does curated-catalog lookup then the reviewed/pinned install modal, unknown names toast and never fall back to git-path install; skill/install uses confirmation then existing hub pipeline; blueprint/<name> maps to a reviewable /blueprint composer command; <plugin>/<path> and open/<path> are in-app navigations.
- A second useEffect subscribes to window.hermesDesktop.onDeepLink and returns early if payload.kind is missing; mcp/install calls requestMcpInstallFromDeepLink; action.type connection-done calls resumeAccountConnect or openConnectionDoneLink with stored session ID mapping via storedSessionIdForNotification, runtimeIdByStoredSessionId, and storedSessionIdForRuntimeId.
- Connection-done link only shows/activates its watcher and does not move any row; composer-blueprint maps params to slots using a shlex-style split.

## Concepts
- React hooks useEffect cleanup unsubscribe
- desktop app IPC integration window.hermesDesktop
- deep link routing hermes:// scheme
- plugin notification actions
- MCP install flow confirmation
- TypeScript

## Files
- `/home/davec/.hermes/hermes-agent/apps/desktop/src/app/contrib/hooks/use-desktop-integrations.ts`

_Importance: 2 · Confidence: 1_
