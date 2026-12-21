---
type: CommandRun
title: Extract SSH profile inventory from old Electron main
description: Ran python to print probeSshProfileInventory and surrounding code from /tmp/old-electron-main.mjs
resource: agentmemory://observation/obs_mvuh8yhx_8a63442aaf18
tags: ["SSH profile inventory", "Electron main process", "roster enumeration", "commandrun"]
timestamp: 2026-10-30T04:33:39.233554+00:00
source: agentmemory
session_id: 20261029_231630_f90a63
importance: 4
confidence: 1
---
# Summary

A terminal command extracted the probeSshProfileInventory async function and the beginning of enumerateRegistryAgentSources from /tmp/old-electron-main.mjs. The function implements retry-throttled SSH roster discovery: normalize config, open SSH connection, enumerate remote Hermes profiles, cache profiles and install ID, then close the connection. This reveals the legacy Electron desktop SSH roster enumeration pattern.

## Facts
- Command extracted ~3000 chars from /tmp/old-electron-main.mjs starting at probeSshProfileInventory
- probeSshProfileInventory(connection) checks shouldRetrySshInventory with sshRosterCache, sshInventoryAttemptedAt, Date.now(), SSH_INVENTORY_RETRY_MS before proceeding
- Function normalizes SSH config via normalizeSshConfig with mode "ssh" and connection host/user/port/keyPath/remoteHermesPath
- Creates SSH probe with createSshProbeConnection using sshRememberLog and desktopSshBinary()
- On success: lists remote Hermes profiles via listRemoteHermesProfiles, caches non-empty profiles in sshRosterCache, reads remote install ID via readRemoteInstallId into connectionInstallIds
- Errors are logged via sshRememberLog; finally block awaits ssh.close()
- Output also shows start of enumerateRegistryAgentSources with enumeration deadline via Promise.race and registry connection mapping for ssh/local kinds

## Concepts
- SSH profile inventory
- Electron main process
- roster enumeration

## Files
- `/tmp/old-electron-main.mjs`

_Importance: 4 · Confidence: 1_
