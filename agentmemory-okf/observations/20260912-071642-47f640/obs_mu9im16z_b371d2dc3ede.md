---
type: CommandRun
title: Read Electron fs-ipc.ts desktop plugin and logs root handlers
description: sed lines 95-125 of electron/fs-ipc.ts in Hermes desktop app
resource: agentmemory://observation/obs_mu9im16z_b371d2dc3ede
tags: ["Electron IPC handlers", "desktop plugin root resolution", "profile-scoped migration", "reconcile unified desktop halves", "commandrun"]
timestamp: 2026-09-20T07:48:56.839063+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 4
confidence: 1
---
# Summary

Read lines 95-125 of electron/fs-ipc.ts revealing Electron IPC handlers for desktop plugin root resolution and logs directory. The desktop plugin root is intentionally app-level (not profile-scoped) so plugins persist across profile/gateway/machine switches, with legacy profile-scoped plugins migrated up once. A reconcile function syncs the app-level copy with gateway-installed packages on demand.

## Facts
- File read: ~/.hermes/hermes-agent/apps/desktop/electron/fs-ipc.ts, lines 95-125
- desktopPluginsRoot() resolves app-level desktop plugin root at HERMES_HOME/DESKTOP_PLUGINS_DIR, never profile-scoped
- Migration function migrateProfileScopedDesktopPlugins moves older profile-scoped plugins up to app level once
- reconcileUnifiedDesktopHalves keeps app-level desktop plugin copy tracking the package after install/update/uninstall via gateway
- IPC handler hermes:fs:desktopPluginsRoot exposes the desktop plugins root to renderer
- IPC handler hermes:fs:reconcileDesktopPlugins triggers on-demand reconciliation
- IPC handler hermes:fs:logsRoot returns local logs root at <HERMES_HOME>/logs, profile-aware

## Concepts
- Electron IPC handlers
- desktop plugin root resolution
- profile-scoped migration
- reconcile unified desktop halves

## Files
- `~/.hermes/hermes-agent/apps/desktop/electron/fs-ipc.ts`

_Importance: 4 · Confidence: 1_
