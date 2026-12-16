---
type: CommandRun
title: Inspect LevelDB local storage for Hermes desktop settings
description: Python script scan of Hermes application state
resource: agentmemory://observation/obs_mvwrj632_37e19d69c9c7
tags: ["LevelDB", "Application Local Storage", "Configuration inspection", "commandrun"]
timestamp: 2026-10-31T18:57:04.138258+00:00
source: agentmemory
session_id: local-3e140115fa5d0f8d79b0b0d66a75b1a9bb9f93977fb8d92d9edb1f39b3fb3435
importance: 4
confidence: 1
---
# Summary

The agent executed a Python script to binary-search through LevelDB files to extract specific application configuration states. This was used to verify the current setting for 'showAllProfiles' in the Hermes desktop application.

## Facts
- Target directory: ~/Library/Application Support/Hermes/Local Storage/leveldb
- Searched for specific keys: hermes.desktop.showAllProfiles, hermes.desktop.sidebarProfileFilter, etc.
- Found key 'hermes.desktop.showAllProfiles' set to 'true' in file 036657.log

## Concepts
- LevelDB
- Application Local Storage
- Configuration inspection

## Files
- `~/Library/Application Support/Hermes/Local Storage/leveldb/036657.log`
- `/tmp/ldb3.py`

_Importance: 4 · Confidence: 1_
