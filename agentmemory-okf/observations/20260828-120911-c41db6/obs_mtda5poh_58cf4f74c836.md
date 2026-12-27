---
type: CommandRun
title: Grepped remote-lifecycle.ts for connection and lifecycle symbols
description: Inspected SSH remote Hermes dashboard lifecycle implementation
resource: agentmemory://observation/obs_mtda5poh_58cf4f74c836
tags: ["SSH remote lifecycle", "served-token adoption", "spawn nonce", "remote Hermes path resolution", "commandrun"]
timestamp: 2026-08-28T18:23:40.862527+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 3
confidence: 1
---
# Summary

The grep surveyed remote-lifecycle.ts to understand how Desktop connects to and manages remote Hermes dashboards over SSH. It revealed lockfile-based reuse, spawn-nonce validation, served-token fingerprinting, remote Hermes path resolution, and version probing.

## Facts
- File inspected: /Users/davec/.hermes/hermes-agent/apps/desktop/electron/remote-lifecycle.ts
- Module implements pure, Electron-free remote Hermes dashboard lifecycle over SSH, including reuse via lockfile and spawned detached dashboards.
- It supports served-token adoption, where the SERVED token fingerprint lands in the lockfile rather than the minted token.
- SSH reuse requires matching sshOwnerNonce against spawnNonce via classifySshReuseProof.
- fingerprintToken hashes the token with SHA-256 and never stores the raw secret.
- Paths include connectReservationPath as ownershipDirectory/.connect.lock, spawnLogPath as ownershipDirectory/<spawnNonce>.log, and spawnTokenPath as ownershipDirectory/<spawnNonce>.token.
- locateHermes(ssh, remoteHermesPath) returns resolveLauncher(remoteHermesPath) when the supplied path is executable; otherwise it errors with guidance to set the Hermes path explicitly.
- probeHermesVersion(ssh, hermesPath) runs expandRemotePath(hermesPath) --version 2>&1 and trims the output.

## Concepts
- SSH remote lifecycle
- served-token adoption
- spawn nonce
- remote Hermes path resolution

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/remote-lifecycle.ts`

_Importance: 3 · Confidence: 1_
