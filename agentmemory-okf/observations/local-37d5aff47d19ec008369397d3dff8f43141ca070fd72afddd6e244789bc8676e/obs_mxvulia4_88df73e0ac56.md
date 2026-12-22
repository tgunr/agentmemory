---
type: CommandRun
title: Searched keychain usage in Hermes desktop app
description: Terminal grep for keychain references and port 8642 in config files
resource: agentmemory://observation/obs_mxvulia4_88df73e0ac56
tags: ["Electron safeStorage", "OS keychain", "credential storage", "commandrun"]
timestamp: 2026-12-20T12:54:30.600858+00:00
source: agentmemory
session_id: local-37d5aff47d19ec008369397d3dff8f43141ca070fd72afddd6e244789bc8676e
importance: 5
confidence: 1
---
# Summary

An investigative grep was run to locate all keychain-related code in the Hermes desktop Electron application and check config files for port 8642. The search revealed extensive use of Electron safeStorage for OS-keychain-backed encryption across main.ts, native-token-store.ts, native-oauth.ts, bootstrap-platform.ts, settings, and global type definitions, with strict error handling when the keychain is unavailable. This maps the credential storage architecture for the desktop gateway integration.

## Facts
- Command ran in ~/.hermes/hermes-agent, grepping for "keychain" in .ts/.tsx/.swift/.js files, excluding node_modules, .build, and tests
- Second part searched for "8642" in ~/.hermes/config.yaml and ~/Library/Application Support/Hermes*
- Keychain matches found under .kilo/worktrees/foil-mailman/apps/desktop/electron/ in main.ts, native-token-store.ts, native-oauth.ts, bootstrap-platform.ts
- native-token-store.ts line 36: throws when OS keychain is unavailable; line 104: keychain write failure is authoritative; line 147: locked/unavailable keychain must not cost credentials
- bootstrap-platform.ts lines 115-118: Chromium keychain backend switch and hermes desktop launcher detects session keychain for gateway tokens
- Matches also in e2e at-rest-connection-token.spec.ts, gateway-settings.tsx line 47, and global.d.ts lines 736, 764, 845 regarding OS-keychain-backed Electron safeStorage encryption
- Output truncated; minified dist-webapp JS references storage-related modules

## Concepts
- Electron safeStorage
- OS keychain
- credential storage

## Files
- `.kilo/worktrees/foil-mailman/apps/desktop/electron/main.ts`
- `.kilo/worktrees/foil-mailman/apps/desktop/electron/native-token-store.ts`
- `.kilo/worktrees/foil-mailman/apps/desktop/electron/native-oauth.ts`
- `.kilo/worktrees/foil-mailman/apps/desktop/electron/bootstrap-platform.ts`
- `.kilo/worktrees/foil-mailman/apps/desktop/e2e/at-rest-connection-token.spec.ts`
- `.kilo/worktrees/foil-mailman/apps/desktop/src/app/settings/gateway-settings.tsx`
- `.kilo/worktrees/foil-mailman/apps/desktop/src/global.d.ts`
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
