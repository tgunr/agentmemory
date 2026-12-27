---
type: FileRead
title: remote-lifecycle.ts lines 80-183: lockfile skew, path validation, locateHermes
description: Electron remote backend lifecycle helpers
resource: agentmemory://observation/obs_mtf814nj_a4d1d3015c99
tags: ["remote lifecycle", "lockfile skew", "ownership guard", "SSH remote path validation", "hermes executable resolution", "fileread"]
timestamp: 2026-08-30T02:59:40.107496+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 5
confidence: 1
---
# Summary

Read a middle section of remote-lifecycle.ts covering spawn nonce validation, lockfile ownership/skew handling, remote path validation/expansion, and hermes executable resolution. The skew sentinel ensures foreign or corrupt lockfiles are not mistaken for absent ones, preventing accidental killing of live tunnels owned by another build.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/electron/remote-lifecycle.ts
- validateSpawnNonce requires a 16-char lowercase hex string
- lockfileSkew/isLockfileSkew implement fail-closed skew detection for backend.lock.json (#95532)
- Skew (unknown schemaVersion, foreign/missing ownershipId, truncated/malformed JSON) must never be conflated with "no lockfile"; reap/cleanup paths (#78872 ownership guard) skip on skew
- connectReservationPath returns ownershipDirectory/.connect.lock; spawnLogPath/spawnTokenPath use spawn nonce
- shq shell-single-quotes a value for remote command interpolation
- validateRemotePath rejects empty, NUL/newline, and requires absolute or ~/ prefix
- expandRemotePath converts ~ to "$HOME" and ~/ paths accordingly
- locateHermes returns candidate path directly; previously followed exec wrappers causing version/capability probe failures (#74411)

## Concepts
- remote lifecycle
- lockfile skew
- ownership guard
- SSH remote path validation
- hermes executable resolution

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/remote-lifecycle.ts`

_Importance: 5 · Confidence: 1_
