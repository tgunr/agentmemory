---
type: CommandRun
title: Search LevelDB for hermes-bots plugin
description: Searching local storage for specific plugin identifiers
resource: agentmemory://observation/obs_mxmwue2q_72cfa8ef41cd
tags: ["LevelDB", "grep", "plugin discovery", "hermes.plugin.hermes-bots", "commandrun"]
timestamp: 2026-12-14T06:47:28.706514+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 3
confidence: 1
---
# Summary

The system ran a grep command across LevelDB files to detect the presence of the hermes-bots plugin in the local application support directory. The search successfully located two matches in the MANIFEST file.

## Facts
- Command searched ~/Library/Application Support/Hermes/Local Storage/leveldb/* for "hermes.plugin.hermes-bots"
- Found 2 occurrences in MANIFEST-000001
- Exit code was 0 (rc=0)

## Concepts
- LevelDB
- grep
- plugin discovery
- hermes.plugin.hermes-bots

## Files
- `~/Library/Application Support/Hermes/Local Storage/leveldb/MANIFEST-000001`

_Importance: 3 · Confidence: 1_
