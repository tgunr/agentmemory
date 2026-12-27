---
type: FileRead
title: Read ssh-connection.ts — electron-free OpenSSH ControlMaster manager
description: /Users/davec/.hermes/hermes-agent/apps/desktop/electron/ssh-connection.ts
resource: agentmemory://observation/obs_mtda4kco_4a7f162e4071
tags: ["OpenSSH ControlMaster", "SSH connection management", "ControlPersist", "BatchMode", "StrictHostKeyChecking", "fileread"]
timestamp: 2026-08-28T18:22:47.301351+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

Read the first 120 lines of ssh-connection.ts, an electron-free OpenSSH ControlMaster wrapper for Desktop SSH remote mode. It shells out to the system ssh client to inherit user config and agent auth, with strict target validation, BatchMode, trust-on-first-use host key policy, and hard per-operation timeouts to avoid indefinite hangs after laptop sleep.

## Facts
- Path: /Users/davec/.hermes/hermes-agent/apps/desktop/electron/ssh-connection.ts
- Pure, electron-free OpenSSH ControlMaster connection manager for Desktop SSH remote mode
- Uses system `ssh` client (not a JS SSH library) to inherit ~/.ssh/config, agent, jump hosts (ProxyJump), hardware keys
- No `import 'electron'` so it is unit-testable without Electron; main.ts wires it into the electron-coupled lifecycle
- Conventions mirror tools/environments/ssh.py: ControlMaster=auto + ControlPersist reuses one TCP/auth handshake across exec/forward operations
- Hashed control-socket filename under short tmpdir to stay under macOS 104-byte sun_path Unix domain socket limit
- BatchMode=yes on every programmatic invocation; fails fast on interactive auth (passphrase/2FA)
- StrictHostKeyChecking=accept-new (trust-on-first-use, log fingerprint); host-key change fails closed
- Hard timeouts: DEFAULT_CONNECT_TIMEOUT_MS=15000, DEFAULT_EXEC_TIMEOUT_MS=20000, DEFAULT_FORWARD_TIMEOUT_MS=15000; CONTROL_PERSIST_SECONDS=300
- validateSshTarget() rejects control chars, leading dash, whitespace, commas, and suspicious colons; never echoes suspect segments

## Concepts
- OpenSSH ControlMaster
- SSH connection management
- ControlPersist
- BatchMode
- StrictHostKeyChecking

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/ssh-connection.ts`

_Importance: 4 · Confidence: 1_
