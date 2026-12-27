---
type: CommandRun
title: Searched electron source for SSH path and spawnFn usage
description: Investigating how SshConnection spawns processes in hermes-agent desktop app
resource: agentmemory://observation/obs_mtdaybvs_40fc06dcbf1b
tags: ["SshConnection", "spawnFn dependency injection", "electron main process SSH mode handling", "commandrun"]
timestamp: 2026-08-28T18:45:56.005875+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

Ran grep searches to determine if the codebase references absolute ssh binary paths and how SshConnection spawns child processes. Found that SSH is treated as a mode string throughout main.ts with no hardcoded ssh binary path, and that SshConnection uses spawnFn injection for testability, with tests in ssh-connection.test.ts demonstrating scripted spawn functions.

## Facts
- No absolute SSH binary paths (e.g., /usr/bin/ssh) found in electron source
- SSH mode string handling appears throughout electron/main.ts at lines 8877, 8998, 9325, 9332, 9429, 9442, 9469, 9476, 9482, 9507
- spawnFn is used as a dependency injection parameter in electron/ssh-connection.test.ts for testing SshConnection
- SshConnection constructor accepts { spawnFn, controlDir, connectTimeoutMs } options
- Command ran in /Users/davec/.hermes/hermes-agent/apps/desktop

## Concepts
- SshConnection
- spawnFn dependency injection
- electron main process SSH mode handling

## Files
- `electron/main.ts`
- `electron/ssh-connection.test.ts`

_Importance: 5 · Confidence: 1_
