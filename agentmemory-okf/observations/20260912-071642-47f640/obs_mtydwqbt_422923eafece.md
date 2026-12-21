---
type: FileRead
title: Listed Hermes macOS Application Support directory contents
description: Read /tmp/ku_appsup.txt containing a listing of Hermes app support and prefs dirs
resource: agentmemory://observation/obs_mtydwqbt_422923eafece
tags: ["macOS Application Support directory", "Electron app data layout", "Hermes configuration files", "app preferences plist", "fileread"]
timestamp: 2026-09-12T12:51:49.950464+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

The agent read a captured directory listing of the Hermes application support folder on macOS, revealing Electron-style cache/storage directories alongside numerous JSON config and state files. This maps where Hermes stores profile, connection, and desktop settings, useful for diagnosing configuration or persistence behavior. Note secure-token-storage.json exists but its contents were not exposed.

## Facts
- App support directory: /Users/davec/Library/Application Support/Hermes
- Contains Chromium/Electron-style storage dirs: blob_storage, Cache, Code Cache, GPUCache, DawnGraphiteCache, DawnWebGPUCache, Local Storage, Partitions, composer-images
- Config/state JSON files present: active-profile.json, backend-ownership.json, connection.json, connections.json, desktop-installation.json, disable-f12.json, keep-awake.json, native-theme.json, project-dir.json, quick-entry.json, secure-token-storage.json
- Other state files: Cookies, Cookies-journal, DIPS, DIPS-wal, Network Persistent State, Preferences, DevToolsActivePort
- Most recently modified: Preferences and disable-f12.json and keep-awake.json (Sep 12 07:34), connections.json (Sep 12 07:47), DIPS-wal (Sep 12 07:21), backend-ownership.json (Sep 10 09:02)
- secure-token-storage.json modified Aug 28 10:39 (contents not viewed; likely sensitive)
- prefs section lists /Users/davec/Library/Preferences/com.nousresearch.hermes.plist (1336 bytes, Sep 10 06:46)
- Source file /tmp/ku_appsup.txt is 34 lines, 2084 bytes

## Concepts
- macOS Application Support directory
- Electron app data layout
- Hermes configuration files
- app preferences plist

## Files
- `/tmp/ku_appsup.txt`
- `/Users/davec/Library/Application Support/Hermes`
- `/Users/davec/Library/Application Support/Hermes/connections.json`
- `/Users/davec/Library/Application Support/Hermes/Preferences`
- `/Users/davec/Library/Application Support/Hermes/active-profile.json`
- `/Users/davec/Library/Application Support/Hermes/backend-ownership.json`
- `/Users/davec/Library/Preferences/com.nousresearch.hermes.plist`

_Importance: 3 · Confidence: 1_
