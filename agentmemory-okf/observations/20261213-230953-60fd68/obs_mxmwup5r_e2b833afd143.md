---
type: CommandRun
title: Search LevelDB files for hermes.plugin
description: Scanning Hermes local storage for plugin identifiers
resource: agentmemory://observation/obs_mxmwup5r_e2b833afd143
tags: ["LevelDB", "plugin discovery", "binary grep", "commandrun"]
timestamp: 2026-12-14T06:47:43.071421+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 4
confidence: 1
---
# Summary

The command searched LevelDB storage files for the 'hermes.plugin' string to identify registered plugins. While the data files (.ldb and .log) returned zero matches, the MANIFEST file indicates the presence of plugin metadata.

## Facts
- Target directory: ~/Library/Application Support/Hermes/Local Storage/leveldb
- Files scanned: 000682.ldb, 000689.log, 000691.ldb, MANIFEST-000001
- MANIFEST-000001 contains 2 occurrences of the string 'hermes.plugin'
- grep command used LC_ALL=C to ensure consistent byte-wise matching

## Concepts
- LevelDB
- plugin discovery
- binary grep

## Files
- `~/Library/Application Support/Hermes/Local Storage/leveldb/000682.ldb`
- `~/Library/Application Support/Hermes/Local Storage/leveldb/000689.log`
- `~/Library/Application Support/Hermes/Local Storage/leveldb/000691.ldb`
- `~/Library/Application Support/Hermes/Local Storage/leveldb/MANIFEST-000001`

_Importance: 4 · Confidence: 1_
