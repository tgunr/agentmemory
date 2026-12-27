---
type: CommandRun
title: Found ssh spawn helper in electron/ssh-connection.ts
description: Searched electron directory for child_process and ssh spawn usage
resource: agentmemory://observation/obs_mtdat49z_6a01f7a368fc
tags: ["child_process spawn", "dependency injection", "ssh connection", "electron", "commandrun"]
timestamp: 2026-08-28T18:41:52.868360+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

Searched the electron directory for programmatic ssh invocation patterns. Found that SSH connections are managed in electron/ssh-connection.ts via a runSsh wrapper around node:child_process spawn, with spawnFn dependency injection for testability. The 'ssh' mode is heavily referenced throughout electron/main.ts.

## Facts
- electron/ssh-connection.ts imports { spawn } from 'node:child_process' at line 32
- runSsh function at line 399 spawns 'ssh' with injectable spawnFn for testing
- child = spawnFn('ssh', args, { stdio: [...] }) at line 413
- this._spawnFn = opts.spawnFn || spawn at line 585 enables dependency injection
- result = await runSsh(...) called at line 695 with connect timeout and signal
- electron/main.ts references 'ssh' mode across multiple lines (9482, 9531, 10312, etc.)

## Concepts
- child_process spawn
- dependency injection
- ssh connection
- electron

## Files
- `electron/ssh-connection.ts`
- `electron/main.ts`

_Importance: 5 · Confidence: 1_
