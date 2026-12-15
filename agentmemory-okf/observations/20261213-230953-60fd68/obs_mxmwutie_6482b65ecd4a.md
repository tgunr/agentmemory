---
type: CommandRun
title: Inspect LevelDB for Hermes plugin identifiers
description: Searching local storage for registered plugin namespaces
resource: agentmemory://observation/obs_mxmwutie_6482b65ecd4a
tags: ["LevelDB", "plugin architecture", "data migration", "Hermes plugin", "commandrun"]
timestamp: 2026-12-14T06:47:48.710208+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 5
confidence: 1
---
# Summary

The user ran a shell command to extract and count unique Hermes plugin identifiers from the local LevelDB storage. This was done to identify which bot plugins are currently registered or migrated within the local Hermes environment.

## Facts
- Located in ~/Library/Application Support/Hermes/Local Storage/leveldb
- Identified plugin: hermes.plugin.hermes-bots.bot-meta-v2-migrated
- Identified plugin: hermes.plugin.hermes-bots.selected-roster-bot-v1
- Used grep on MANIFEST-000001 and various .ldb/.log files

## Concepts
- LevelDB
- plugin architecture
- data migration
- Hermes plugin

## Files
- `~/Library/Application Support/Hermes/Local Storage/leveldb/MANIFEST-000001`
- `~/Library/Application Support/Hermes/Local Storage/leveldb/000682.ldb`
- `~/Library/Application Support/Hermes/Local Storage/leveldb/000691.ldb`
- `~/Library/Application Support/Hermes/Local Storage/leveldb/000689.log`

_Importance: 5 · Confidence: 1_
