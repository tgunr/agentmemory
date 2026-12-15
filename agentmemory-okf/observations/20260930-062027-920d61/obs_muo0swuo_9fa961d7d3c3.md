---
type: FileRead
title: Read gateway-ssh-connection-debug.md
description: Technical reference for troubleshooting SSH connection issues in hermes-desktop
resource: agentmemory://observation/obs_muo0swuo_9fa961d7d3c3
tags: ["SSH control sockets", "hostname resolution trap", "mDNS", "Electron child process spawning", "IPv6/ULA connectivity", "fileread"]
timestamp: 2026-09-30T11:26:57.356865+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 5
confidence: 1
---
# Summary

The document provides a decisive diagnostic path for SSH connection failures in the Hermes desktop app. It identifies hostname resolution (AAAA/ULA records) as a primary culprit and provides specific commands to verify connection status via control sockets.

## Facts
- The desktop app uses system `/usr/bin/ssh` via `spawnFn` in `electron/ssh-connection.ts`, not the `ssh2` library.
- `No route to host` errors are often caused by hostname resolution traps (mDNS/IPv6/ULA) rather than actual network outages.
- Control sockets are stored in `~/.hermes/desktop-ssh/*.sock`.
- A known fix for resolution issues is replacing hostnames with literal IPv4 addresses in `~/Library/Application Support/Hermes/connections.json`.
- The app does not inherit `PATH` modifications for its `ssh` calls, so PATH-wrapping/intercepting doesn't work.
- Stale error states can persist in-memory; a full Cmd+Q relaunch is required to clear them.

## Concepts
- SSH control sockets
- hostname resolution trap
- mDNS
- Electron child process spawning
- IPv6/ULA connectivity

## Files
- `references/gateway-ssh-connection-debug.md`
- `electron/ssh-connection.ts`

_Importance: 5 · Confidence: 1_
