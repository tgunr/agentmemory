---
type: FileRead
title: Read compiled Electron main bundle gateway helpers
description: Inspected apps/desktop/dist/electron-main.mjs around lines 2586-2635
resource: agentmemory://observation/obs_mt3dnmku_467722c200f0
tags: ["Electron main process", "Gateway WebSocket", "OAuth ticket", "Remote SSH profile", "fileread"]
timestamp: 2026-08-21T20:03:53.737154+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 2
confidence: 1
---
# Summary

The inspected section contains compiled Electron main-process helpers for gateway WebSocket URL resolution and remote SSH dashboard profile selection. It shows OAuth-aware ticket minting, token-based URL construction, auth-rejection handling, and profile key normalization.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/dist/electron-main.mjs
- Read 50 lines starting at offset 2586 from a 27877-line compiled bundle.
- gatewayWsUrlIpcResult returns { ok: true, wsUrl } on success or { ok: false, error, needsOauthLogin? } on failure.
- resolveTestWsUrl uses OAuth ticket minting when authMode is "oauth", requires a mintTicket dependency, and builds a WebSocket URL with the ticket.
- In token mode, resolveTestWsUrl returns null when no token is present, otherwise builds a WebSocket URL with the token.
- connectionScopeKey trims a profile string and returns null when empty.
- resolveRemoteSshDashboardProfile prefers a configured non-default remote profile, otherwise derives a profile from a pool/profile key.

## Concepts
- Electron main process
- Gateway WebSocket
- OAuth ticket
- Remote SSH profile

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/dist/electron-main.mjs`

_Importance: 2 · Confidence: 1_
