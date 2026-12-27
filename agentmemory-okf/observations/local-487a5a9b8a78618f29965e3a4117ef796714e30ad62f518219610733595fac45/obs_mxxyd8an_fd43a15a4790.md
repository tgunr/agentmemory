---
type: CommandRun
title: Inspected Hermes app data directory and searched for .db files
description: Terminal command on macOS listing /Users/davec/Library/Application Support/Hermes and searching for *.db files
resource: agentmemory://observation/obs_mxxyd8an_fd43a15a4790
tags: ["Hermes app data directory", "Chromium/Electron user data profile", "SQLite .db file discovery", "terminal command execution", "commandrun"]
timestamp: 2026-12-22T00:15:35.231483+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 3
confidence: 1
---
# Summary

The agent inspected the Hermes application support directory on macOS to locate a database file. The directory resembles a Chromium/Electron user profile with various config and state files and at least one SQLite file; the complete .db listing was cut off by output truncation.

## Facts
- Command ran: ls -la on /Users/davec/Library/Application Support/Hermes plus find for *.db files, with stderr suppressed and head limiting results
- Status ok, duration 429 ms, no error message
- Directory contains Chromium/Electron-style profile data: Cookies, Cookies-journal, Local State, Preferences, DIPS, DIPS-wal, Network Persistent State, TransportSecurity, WebStorage, Local Storage, Partitions, blob_storage
- Also contains app config/state files: keep-awake.json, minimize-to-tray.json, native-theme.json, disable-f12.json, connection.json, connections.json, backend-ownership.json, active-profile.json, prepared-submissions file
- declarative_performance_observer.db (32768 bytes) exists in the directory; full find output for *.db was truncated in the observation, so complete list of .db files is unknown

## Concepts
- Hermes app data directory
- Chromium/Electron user data profile
- SQLite .db file discovery
- terminal command execution

## Files
- `/Users/davec/Library/Application Support/Hermes`

_Importance: 3 · Confidence: 1_
