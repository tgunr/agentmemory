---
type: Search
title: Located sanitizeConnectionsRegistry in Electron main.ts
description: Search for renderer-facing sanitization of the desktop connections registry
resource: agentmemory://observation/obs_mtd89ov7_254d9dea3d5c
tags: ["Electron IPC", "sanitizeConnectionsRegistry", "secret masking and token preview", "secure token storage probe", "quarantined entries", "search"]
timestamp: 2026-08-28T17:30:47.199681+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 6
confidence: 1
---
# Summary

A search found the registry sanitization logic in the Electron main process. The function strips secret material before renderer exposure while preserving connection metadata and secure-storage status, which is relevant to debugging IPC leakage and Connections panel behavior.

## Facts
- Function sanitizeConnectionsRegistry is defined at line 9187 in /Users/davec/.hermes/hermes-agent/apps/desktop/electron/main.ts and defaults its registry argument to readDesktopConnectionsRegistry().
- It probes secure token storage with probeSecureTokenStorage and exposes the result as secureTokenStorage, allowing the Connections panel to offer a plain-text opt-in on keyring-less Linux.
- Output includes version, primary, launchMode, lastUsed, secureTokenStorage, sanitized connections, and quarantined notices mapped to only reason and best-effort label; raw quarantined entries stay in the file and can carry token envelopes (#94246).
- Helper sanitizeRegistryConnection at line 9167 destructures out token and headers, decrypts the token with decryptDesktopSecret, and returns tokenSet, tokenPreview, optional installId from connectionInstallIds, and headerNames keys only.
- Header values are secrets and never cross the IPC boundary; the renderer receives only header names to render the edit form.

## Concepts
- Electron IPC
- sanitizeConnectionsRegistry
- secret masking and token preview
- secure token storage probe
- quarantined entries

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/main.ts`

_Importance: 6 · Confidence: 1_
