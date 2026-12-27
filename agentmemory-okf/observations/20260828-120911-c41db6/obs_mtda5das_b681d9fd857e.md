---
type: FileRead
title: SSH bootstrap logic in electron main.ts
description: Lines 10160-10267 of main.ts handling SSH connection creation, lifecycle, and teardown
resource: agentmemory://observation/obs_mtda5das_b681d9fd857e
tags: ["SSH connection management", "Electron main process", "remote lifecycle bootstrap", "connection teardown", "fileread"]
timestamp: 2026-08-28T18:23:24.816876+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 3
confidence: 1
---
# Summary

Read a section of electron/main.ts showing the SSH connection bootstrap routine. It manages existing and new SSH connections, selects a platform-specific remote lifecycle, handles errors by tearing down wedged masters, and performs lease assertion and rollback on failure. This matters because it reveals how remote desktop SSH tunnels are established and recovered in the Electron main process.

## Facts
- File read: /Users/davec/.hermes/hermes-agent/apps/desktop/electron/main.ts, offset 10160, limit 130
- Existing SSH connections are torn down if the fingerprint differs from the expected fingerprint
- Stale SSH connections are closed and deleted from sshConnections if ssh.isAlive() returns false
- A new SshConnection is created when none exists, using sshConfig host/user/port/keyPath and options including rememberLog, ownershipId, scope, effectiveConfigFingerprint
- Force cleanup is registered via lease.onForceCleanup(() => ssh.close()) on newly created connections
- Platform-specific lifecycle is selected: connectWindowsRemote for Windows, remoteLifecycle.connect otherwise
- On bootstrap failure, newly created SSH connections are closed; reused connections trigger teardownSshConnection to clear a wedged master (referencing issue #82679)
- Errors are annotated with err.sshError and err.isSshBootstrap = true before rethrowing
- lease.assertCurrent() is called after success; on failure rollbackSshBootstrapResult is invoked

## Concepts
- SSH connection management
- Electron main process
- remote lifecycle bootstrap
- connection teardown

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/main.ts`

_Importance: 3 · Confidence: 1_
