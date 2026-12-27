---
type: FileRead
title: Read remote-lifecycle.ts SSH dashboard lifecycle module
description: Pure electron-free TypeScript module for remote Hermes dashboard management over SSH
resource: agentmemory://observation/obs_mtdayxk8_f4ab2f4075ed
tags: ["SSH remote lifecycle", "served-token adoption", "lockfile protocol", "desktop dashboard reuse", "electron-free module", "fileread"]
timestamp: 2026-08-28T18:46:24.102512+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 3
confidence: 1
---
# Summary

Read the remote-lifecycle.ts module which implements a pure, electron-free remote Hermes dashboard lifecycle over SSH. It composes an injected SshConnection with HTTP probes through an established tunnel and served-token adoption, supporting dashboard reuse via lockfile plus authenticated /api/status probe, fresh spawning of --isolated --port 0 dashboards, and served-token reconciliation. The file defines protocol constants, token minting/fingerprinting, ownership validation, and reuse proof classification logic.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/electron/remote-lifecycle.ts
- LOCKFILE_SCHEMA_VERSION = 2; PROTOCOL_VERSION = 1
- REMOTE_LOCK_DIR = '~/.hermes/desktop-ssh'; SUPPORTED_REMOTE_OS = Linux, Darwin
- DEFAULT_READY_TIMEOUT_MS = 45_000; READY_POLL_INTERVAL_MS = 750; REMOTE_NOFILE_SOFT_LIMIT = 65_536
- READY_RE = /^HERMES_(?:BACKEND|DASHBOARD)_READY port=(\d+)/m
- No 'import electron' — unit-testable with node --test; real dependencies wired by main.ts
- Serves fingerprint (SHA256 truncated to 32 hex) of served token in lockfile, never raw secret
- Functions include classifySshReuseProof, mintToken, fingerprintToken, validateOwnershipId, validateSpawnNonce, ownershipDirectory, lockfilePath

## Concepts
- SSH remote lifecycle
- served-token adoption
- lockfile protocol
- desktop dashboard reuse
- electron-free module

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/remote-lifecycle.ts`

_Importance: 3 · Confidence: 1_
