---
type: CommandRun
title: Search for contentHash and builtAt usage
description: Scanning desktop app scripts and electron files
resource: agentmemory://observation/obs_mxnlyyca_3dc75a5ffb59
tags: ["build metadata", "Electron build identity", "bundle swapping", "timestamping", "commandrun"]
timestamp: 2026-12-14T18:30:51.994086+00:00
source: agentmemory
session_id: local-06fdd89d78b159caa562d2f3b85e0cd3621571e4b78fcccdd1cbe6157499a016
importance: 4
confidence: 1
---
# Summary

The agent searched the desktop application codebase to understand how build timestamps and content hashes are managed. This reveals that build metadata (builtAt) is used for detecting bundle swaps and identifying build versions within the Electron application.

## Facts
- grep search identified 'contentHash' and 'builtAt' in scripts/*.mjs and electron/*.ts
- scripts/write-build-stamp.mjs generates builtAt using new Date().toISOString()
- electron/bundle-swap.ts uses builtAt to detect changes between running and on-disk bundles
- electron/install-stamp.ts and electron/launch-build-identity.ts use builtAt for build identity

## Concepts
- build metadata
- Electron build identity
- bundle swapping
- timestamping

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/scripts/bundle-electron-main.mjs`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/scripts/write-build-stamp.mjs`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/bundle-swap.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/install-stamp.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/launch-build-identity.ts`

_Importance: 4 · Confidence: 1_
