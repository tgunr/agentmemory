---
type: Search
title: Electron connections.json registry path discovery
description: Search in the desktop Electron app for registry and config path patterns.
resource: agentmemory://observation/obs_mtd49w25_cfbbd55a2e54
tags: ["Electron app main process", "app.getPath('userData')", "connections.json remote gateway registry", "registry quarantine and corruption recovery", "remote gateway primary configuration", "search"]
timestamp: 2026-08-28T15:38:58.059529+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 7
confidence: 1
---
# Summary

A search for registry and config path patterns located the Electron main process implementation of the remote connection registry and many userData config files. The results show that connections.json is the v2 remote gateway registry, with quarantine and corruption-recovery behavior, and that making a gateway primary writes that file.

## Facts
- Search covered /Users/davec/.hermes/hermes-agent/apps/desktop/electron with a limit of 30 and returned 30 total matches across two files.
- The search pattern included connections.json, REGISTRY_FILE, registryPath, readRegistryFile, writeRegistryFile, and app.getPath('userData').
- desktop-remote-route.test.ts line 311 notes that "Make primary" on a registered remote gateway only writes connections.json.
- main.ts line 563 obtains the app userData directory via app.getPath('userData').
- main.ts defines DESKTOP_CONNECTION_CONFIG_PATH at line 820 as userData/connection.json and DESKTOP_CONNECTIONS_REGISTRY_PATH at line 825 as userData/connections.json.
- Other main.ts userData paths include desktop-installation.json (826), updates.json (827), window-state.json (828), backend-ownership.json (829), managed-ssh-update-recovery.json (830), active-profile.json (837), native-theme.json (927), translucency.json (964), zoom-state.json (2792), favicon-cache.json (5618), hud-state.json (13240), and quick-entry.json (13720).
- Additional paths/dirs include native-oauth-tokens.json (7483), SECRET_STORAGE_POLICY_PATH at 8488, a backend-ready directory (2651), composer-images (5860), default project dir config (4543), and sandbox markers via writeSandboxMarker at 625, 14081, and related use.
- main.ts comments at 8568 describe a v2 connections.json registry; 9034 mentions same mtime-cache plus tighten-mode behavior when connections.json may not exist.
- At 9096 malformed registry entries are quarantined and kept under "quarantined" in connections.json while healthy connections load normally; 9128-9146 preserve an unparseable connections.json in a sidecar and continue with a local-only registry without deleting connection data.
- Line 10514 notes that promoting a gateway to primary via connections.json affects the primary configuration.

## Concepts
- Electron app main process
- app.getPath('userData')
- connections.json remote gateway registry
- registry quarantine and corruption recovery
- remote gateway primary configuration

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/main.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/desktop-remote-route.test.ts`

_Importance: 7 · Confidence: 1_
