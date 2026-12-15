---
type: CommandRun
title: Search for Hermes plugin IDs in LevelDB files
description: Scanning local storage files for specific plugin patterns
resource: agentmemory://observation/obs_mxmwulv4_79b7faebc217
tags: ["LevelDB", "regex search", "plugin architecture", "hermes.plugin", "commandrun"]
timestamp: 2026-12-14T06:47:38.800579+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 3
confidence: 1
---
# Summary

The agent attempted to extract unique Hermes bot plugin identifiers from LevelDB log and data files using grep. No plugin IDs matching the pattern were found in the examined files.

## Facts
- Command targeted specific .ldb and .log files in ~/Library/Application Support/Hermes/Local Storage/leveldb
- Pattern searched: 'hermes.plugin.hermes-bots.[a-z0-9-]+'
- The grep command returned no matches for the specified files (000005.ldb, 000682.ldb, 000689.log, 000691.ldb)

## Concepts
- LevelDB
- regex search
- plugin architecture
- hermes.plugin

## Files
- `~/Library/Application Support/Hermes/Local Storage/leveldb/000005.ldb`
- `~/Library/Application Support/Hermes/Local Storage/leveldb/000682.ldb`
- `~/Library/Application Support/Hermes/Local Storage/leveldb/000689.log`
- `~/Library/Application Support/Hermes/Local Storage/leveldb/000691.ldb`

_Importance: 3 · Confidence: 1_
