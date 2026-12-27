---
type: CommandRun
title: Grep for network TCP and ssh spawn patterns in electron files
description: Searched remote-lifecycle.ts and ssh-connection.ts in hermes-agent desktop app
resource: agentmemory://observation/obs_mtdaz8xg_1d3d8dfca9c6
tags: ["dependency injection", "child_process spawn", "SSH connection spawning", "commandrun"]
timestamp: 2026-08-28T18:46:38.831036+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

Investigated whether remote-lifecycle.ts makes direct TCP/network connections (none found) and how SshConnection.spawn is invoked. Confirmed ssh-connection.ts uses an injectable spawnFn dependency-injection pattern to spawn 'ssh' processes, allowing test mocking, with spawnFn threaded through multiple connection and forward operations.

## Facts
- Working directory: /Users/davec/.hermes/hermes-agent/apps/desktop
- No matches found for net.connect/net.createConnection/fetch/http.get/http.request/.connect/dial/socket in electron/remote-lifecycle.ts
- electron/ssh-connection.ts defines runSsh(args, { timeoutMs, spawnFn = spawn, ... }) at line 399 with injectable spawnFn for tests
- ssh-connection.ts spawnFn usage at lines: 413, 545, 585, 645, 695, 720, 738, 760, 784, 818, 888, 918, 947
- SshConnection uses this._spawnFn set from opts.spawnFn || spawn (line 585) and calls child_process spawn('ssh', args, ...) via the injected function

## Concepts
- dependency injection
- child_process spawn
- SSH connection spawning

## Files
- `electron/remote-lifecycle.ts`
- `electron/ssh-connection.ts`

_Importance: 5 · Confidence: 1_
