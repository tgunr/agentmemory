---
type: CommandRun
title: Inspect LevelDB storage for plugin metadata
description: Searching local Hermes storage for specific patterns
resource: agentmemory://observation/obs_mxmwv3ho_9612299df91b
tags: ["LevelDB", "data extraction", "bot metadata", "plugin storage", "commandrun"]
timestamp: 2026-12-14T06:48:01.644022+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 5
confidence: 1
---
# Summary

The user executed a grep command on LevelDB files to find mentions of "plugin" and extract related metadata keys. The search successfully identified a bot metadata section within the ldb files.

## Facts
- Target directory: ~/Library/Application Support/Hermes/Local Storage/leveldb
- Found 2 occurrences of "plugin" in 000691.ldb
- Identified string pattern: -bots.bot-meta-v2

## Concepts
- LevelDB
- data extraction
- bot metadata
- plugin storage

## Files
- `~/Library/Application Support/Hermes/Local Storage/leveldb/000691.ldb`
- `~/Library/Application Support/Hermes/Local Storage/leveldb/000682.ldb`
- `~/Library/Application Support/Hermes/Local Storage/leveldb/000689.log`

_Importance: 5 · Confidence: 1_
