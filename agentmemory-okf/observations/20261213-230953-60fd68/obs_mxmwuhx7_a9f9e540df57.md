---
type: CommandRun
title: Inspect Hermes LevelDB storage
description: Searching for plugin identifiers in local storage
resource: agentmemory://observation/obs_mxmwuhx7_a9f9e540df57
tags: ["LevelDB", "local storage", "plugin architecture", "hermes.plugin.hermes-bots", "commandrun"]
timestamp: 2026-12-14T06:47:33.691795+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 4
confidence: 1
---
# Summary

The user executed a terminal command to list files and grep for specific plugin patterns within the Hermes LevelDB local storage. This confirmed the presence of specific bot-related metadata and roster plugins in the database files.

## Facts
- Directory: ~/Library/Application Support/Hermes/Local Storage/leveldb
- Identified plugin: hermes.plugin.hermes-bots.bot-meta-v2-migrated
- Identified plugin: hermes.plugin.hermes-bots.selected-roster-bot-v1
- Storage format: LevelDB

## Concepts
- LevelDB
- local storage
- plugin architecture
- hermes.plugin.hermes-bots

## Files
- `~/Library/Application Support/Hermes/Local Storage/leveldb/MANIFEST-000001`
- `~/Library/Application Support/Hermes/Local Storage/leveldb/000682.ldb`
- `~/Library/Application Support/Hermes/Local Storage/leveldb/000691.ldb`

_Importance: 4 · Confidence: 1_
