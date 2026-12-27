---
type: CommandRun
title: Discovered AbacusAI application support data on macOS
description: User ran terminal command to inspect ~/Library/Application Support for AbacusAI files
resource: agentmemory://observation/obs_mti7yp8q_0377d6a61b10
tags: ["Application Support directory", "IndexedDB", "Local Storage", "LevelDB", "AbacusAI", "commandrun"]
timestamp: 2026-09-01T05:21:05.351155+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 5
confidence: 1
---
# Summary

A terminal command searched the user's Library Application Support directory for AbacusAI-related files. It found two directories: the main AbacusAI app data (755M) and AbacusAI Listener (2.7M), including settings, keybindings, language packs, Local Storage, and IndexedDB LevelDB files. This matters because it locates where the AbacusAI desktop application persists user configuration and local database state on macOS.

## Facts
- AbacusAI directory exists at /Users/davec/Library/Application Support/AbacusAI, size 755M
- AbacusAI Listener directory exists at /Users/davec/Library/Application Support/AbacusAI Listener, size 2.7M
- AbacusAI contains User/settings.json, User/keybindings.json, languagepacks.json, and Local Storage
- AbacusAI Listener contains IndexedDB/file__0.indexeddb.leveldb, settings.json, and Local Storage
- Command exit code was 0 with no errors

## Concepts
- Application Support directory
- IndexedDB
- Local Storage
- LevelDB
- AbacusAI

## Files
- `/Users/davec/Library/Application Support/AbacusAI/User/settings.json`
- `/Users/davec/Library/Application Support/AbacusAI/User/keybindings.json`
- `/Users/davec/Library/Application Support/AbacusAI/languagepacks.json`
- `/Users/davec/Library/Application Support/AbacusAI/Local Storage`
- `/Users/davec/Library/Application Support/AbacusAI Listener/IndexedDB/file__0.indexeddb.leveldb`
- `/Users/davec/Library/Application Support/AbacusAI Listener/settings.json`
- `/Users/davec/Library/Application Support/AbacusAI Listener/Local Storage`

_Importance: 5 · Confidence: 1_
