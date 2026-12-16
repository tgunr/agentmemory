---
type: Search
title: Search for application quit lifecycle patterns
description: Searching for Electron and shell-based quit/teardown logic
resource: agentmemory://observation/obs_muqjh0jz_c8cf43287fd6
tags: ["Electron lifecycle events", "graceful shutdown", "process teardown", "race conditions", "before-quit", "search"]
timestamp: 2026-10-02T05:45:07.341581+00:00
source: agentmemory
session_id: 20261002_004400_0ab9d9
importance: 5
confidence: 1
---
# Summary

The search identified various implementations and test cases related to the application shutdown lifecycle. This includes Electron event listeners like 'window-all-closed' and 'before-quit', as well as potential race conditions during remote SSH updates and process termination.

## Facts
- Search patterns included: on-quit, onQuit, before-quit, window-all-closed, and app.quit
- Identified Electron lifecycle events in `apps/desktop/electron/` files
- Found references to `before-quit` race conditions and teardown logic in `remote-lifecycle.ts` and `managed-ssh-update.ts`
- Found shell script teardown logic in `scripts/desktop-update/posix.sh`

## Concepts
- Electron lifecycle events
- graceful shutdown
- process teardown
- race conditions
- before-quit

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/AGENTS.md`
- `/Users/davec/.hermes/hermes-agent/scripts/desktop-update/posix.sh`
- `/Users/davec/.hermes/hermes-agent/ui-tui/scripts/visual/shot.mjs`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/managed-ssh-update.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/update-marker.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/pool-retirement-live-fixture/README.md`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/pool-retirement-live-fixture/main.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/remote-lifecycle.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/quit-finalization.test.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/managed-ssh-update.test.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/scripts/test-desktop.mjs`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/minimize-to-tray-native-fixture/main.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/connection-apply.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/minimize-to-tray.test.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/quit-guard.ts`

_Importance: 5 · Confidence: 1_
