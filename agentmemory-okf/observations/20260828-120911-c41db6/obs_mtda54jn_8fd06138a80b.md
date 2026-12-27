---
type: CommandRun
title: SSH port forwarding and remote Hermes gateway config located
description: Searched electron/ssh-connection.ts and electron/main.ts for remote spawn and port forwarding code
resource: agentmemory://observation/obs_mtda54jn_8fd06138a80b
tags: ["SSH port forwarding", "remote Hermes gateway", "remoteHermesPath", "remoteProfile", "Electron main process", "commandrun"]
timestamp: 2026-08-28T18:23:13.470611+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

Grep results show how the Electron desktop app sets up SSH port forwarding between local and remote ports and wires remoteHermesPath/remoteProfile from saved SSH config into the remote Hermes configuration. The forwarding surface (forward/cancelForward/pickLocalPort) is exposed from ssh-connection.ts and consumed by main.ts for spawning/connecting to a remote Hermes gateway.

## Facts
- Working directory: /Users/davec/.hermes/hermes-agent/apps/desktop
- ssh-connection.ts defines forwardSpec(localPort, remotePort, remoteHost) returning "127.0.0.1:${localPort}:${remoteHost}:${remotePort}" at line 318
- SshConnection class exposes forward(), cancelForward(), and pickLocalPort() at lines 802, 900, 975
- main.ts imports createSshProbeConnection, pickLocalPort, redactSecrets, SshConnection at line 347
- main.ts reads ssh config fields sshRemoteHermesPath and sshRemoteProfile at lines 9383-9384
- main.ts assigns remoteHermesPath and remoteProfile from input or existing block at lines 9536-9537
- main.ts exposes a forwarding interface with forward, cancelForward, pickLocalPort around lines 10035-10039
- main.ts detects remote platform and resolves remote profile using sshConfig.remoteHermesPath/remoteProfile around lines 10204-10214

## Concepts
- SSH port forwarding
- remote Hermes gateway
- remoteHermesPath
- remoteProfile
- Electron main process

## Files
- `electron/ssh-connection.ts`
- `electron/main.ts`

_Importance: 5 · Confidence: 1_
