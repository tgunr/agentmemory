---
type: discovery
title: Hermes Application Support directory structure explored
description: Terminal listing of ~/Library/Application Support/Hermes contents
resource: agentmemory://observation/obs_mtydzu8n_05ef7fc96a5a
tags: ["Application Support directory", "Electron app local storage", "config JSON files", "Hermes app data layout", "discovery"]
timestamp: 2026-09-12T12:54:14.987072+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

A terminal command listed the contents of the Hermes app support directory and ran a recursive find to depth 3, revealing config JSON files, local storage databases, caches, and singleton lock/socket files. This maps the on-disk layout of Hermes application data, useful for understanding where the app persists state, profiles, and cached assets.

## Facts
- Path explored: ~/Library/Application Support/Hermes
- Config JSON files present: active-profile.json, backend-ownership.json, connection.json, connections.json, desktop-installation.json, disable-f12.json, keep-awake.json, native-theme.json, project-dir.json, quick-entry.json, secure-token-storage.json, translucency.json, window-state.json, zoom-state.json
- Database/storage files: DIPS, DIPS-wal, Preferences, TransportSecurity, SharedStorage, SharedStorage-wal, Trust Tokens, Trust Tokens-journal
- Symlinks found: SingletonCookie, SingletonLock, SingletonSocket
- Directories include: blob_storage, Cache, Code Cache, composer-images, DawnGraphiteCache, DawnWebGPUCache, GPUCache, Local Storage, Partitions, Session Storage, Shared Dictionary
- Directory owned by user davec on host mini.local

## Concepts
- Application Support directory
- Electron app local storage
- config JSON files
- Hermes app data layout

## Files
- `~/Library/Application Support/Hermes`

_Importance: 3 · Confidence: 1_
