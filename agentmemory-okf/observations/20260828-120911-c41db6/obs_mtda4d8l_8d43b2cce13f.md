---
type: Search
title: SSH connection handling in desktop main.ts
description: Grep for getConnectionFor/SSH handling in electron/main.ts and related modules
resource: agentmemory://observation/obs_mtda4d8l_8d43b2cce13f
tags: ["SSH connection management", "backend dial claim", "scope-keyed connections", "search"]
timestamp: 2026-08-28T18:22:38.081990+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 3
confidence: 1
---
# Summary

A grep search across the desktop app's main process and electron modules revealed the SSH connection subsystem: a scope-keyed sshConnections Map, SshConnection lifecycle (get/create/delete/isAlive), and supporting modules for dial claims, start-failure classification, and bootstrap platform detection. This maps the connection-management surface for further investigation of SSH backend spawning.

## Facts
- Searched /Users/davec/.hermes/hermes-agent/apps/desktop/electron/main.ts for connection and SSH-related identifiers
- sshConnections is a Map<string, any> declared at line 9667, keyed by scope
- SSH connection lifecycle code spans roughly lines 9880-10184 (get/delete/create SshConnection)
- Imports createSshProbeConnection, pickLocalPort, redactSecrets, SshConnection from './ssh-connection' at line 347
- Related modules found: ssh-connection.ts, backend-dial-claim, backend-start-failure, bootstrap-platform
- Backend dial-claim tests reference scope keys like 'conn:office-ssh::default' and 'conn:office-ssh::work'

## Concepts
- SSH connection management
- backend dial claim
- scope-keyed connections

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/main.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/ssh-connection.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/backend-dial-claim.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/backend-start-failure.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/bootstrap-platform.ts`

_Importance: 3 · Confidence: 1_
