---
type: CommandRun
title: Discovered Kilo app data directories on macOS
description: Filesystem exploration of Kilo installation and user data locations
resource: agentmemory://observation/obs_mvatsqjm_4e1af0c9cde0
tags: ["Kilo Desktop", "application support directory", "kilo.db database", "telemetry", "application config directory", "local share data directory", "commandrun"]
timestamp: 2026-10-16T10:29:33.918557+00:00
source: agentmemory
session_id: 20261016_052544_912a20
importance: 4
confidence: 1
---
# Summary

A terminal command searched multiple macOS locations for Kilo-related files and confirmed the app is installed as Kilo.app with substantial user data in Application Support, ~/.config/kilo, and ~/.local/share/kilo. The largest artifact is a 517MB kilo.db database alongside auth, telemetry, and session export files, indicating Kilo Desktop stores conversation, configuration, and usage data locally.

## Facts
- Kilo.app found at /Applications/Kilo.app, owned by davec:staff, modified Oct 15 16:33
- "Kilo Desktop" directory found at ~/Library/Application Support/Kilo Desktop, modified Oct 16 05:25
- Log files located at Kilo Desktop/Session Storage/000003.log and Kilo Desktop/Local Storage/leveldb/000219.log
- ~/.config/kilo contains kilo.json, kilo.jsonc (26KB), node_modules, opencode, and plugins directories
- ~/.local/share/kilo contains kilo.db (517,558,272 bytes), auth.json, account.json, mcp-auth.json, telemetry-id, telemetry-profile.json
- ~/.local/share/kilo also contains log/, memory/, plans/, snapshot/, storage/, tool-output/ directories and session-export.db (3MB)

## Concepts
- Kilo Desktop
- application support directory
- kilo.db database
- telemetry
- application config directory
- local share data directory

## Files
- `/Applications/Kilo.app`
- `~/Library/Application Support/Kilo Desktop`
- `~/.config/kilo/kilo.jsonc`
- `~/.local/share/kilo/kilo.db`
- `~/.local/share/kilo/log`

_Importance: 4 · Confidence: 1_
