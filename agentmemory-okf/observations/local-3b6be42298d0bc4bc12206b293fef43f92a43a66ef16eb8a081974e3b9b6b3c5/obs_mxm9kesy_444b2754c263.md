---
type: Search
title: Search for protocol version references in desktop app codebase
description: grep for client_upgrade_required/minGatewayVersion/MIN_GATEWAY/protocolVersion in electron and src directories
resource: agentmemory://observation/obs_mxm9kesy_444b2754c263
tags: ["protocol version", "desktop app", "gateway upgrade check", "PROTOCOL_VERSION", "search"]
timestamp: 2026-12-13T19:55:51.922055+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 3
confidence: 1
---
# Summary

A grep search was executed to locate protocol version references and gateway upgrade-related constants in the Hermes desktop application codebase. The search found protocolVersion usage across bootstrap, main process, remote lifecycle, Windows remote lifecycle, desktop install overlay, and global type definition files, but no references to client_upgrade_required, minGatewayVersion, or MIN_GATEWAY constants were found.

## Facts
- Command ran in ~/.hermes/hermes-agent/apps/desktop with a 60s timeout
- Search pattern: client_upgrade_required|minGatewayVersion|MIN_GATEWAY|protocolVersion across *.ts and *.tsx files, excluding tests
- No matches found for client_upgrade_required, minGatewayVersion, or MIN_GATEWAY constants
- protocolVersion references found in electron/bootstrap-runner.ts:951, electron/main.ts:4978, electron/remote-lifecycle.ts:69/524/1398/1730, electron/windows-remote-lifecycle.ts:473/515/910
- protocolVersion references found in src/components/desktop-install-overlay.tsx:233 and src/global.d.ts:1782/1804
- PROTOCOL_VERSION constant is used for version validation in remote-lifecycle.ts and windows-remote-lifecycle.ts
- exit_code: 0, no error

## Concepts
- protocol version
- desktop app
- gateway upgrade check
- PROTOCOL_VERSION

## Files
- `electron/bootstrap-runner.ts`
- `electron/main.ts`
- `electron/remote-lifecycle.ts`
- `electron/windows-remote-lifecycle.ts`
- `src/components/desktop-install-overlay.tsx`
- `src/global.d.ts`

_Importance: 3 · Confidence: 1_
