---
type: CommandRun
title: Extract Hermes LevelDB keys from local storage
description: Scanned ~/Library/Application Support/Hermes/Local Storage/leveldb for known key prefixes
resource: agentmemory://observation/obs_mvwri510_54e2cc5f68a6
tags: ["LevelDB", "key-value storage", "Hermes local storage", "binary key scanning", "commandrun"]
timestamp: 2026-10-31T18:56:16.113282+00:00
source: agentmemory
session_id: local-3e140115fa5d0f8d79b0b0d66a75b1a9bb9f93977fb8d92d9edb1f39b3fb3435
importance: 5
confidence: 1
---
# Summary

A Python script scanned Hermes desktop LevelDB storage files for known key prefixes and printed matching binary chunks. It recovered workspace cwd references, session tile version v2, showAllProfiles=true, and jectScope fragments including reviewOpen and reasoning.collapsedByDefault, indicating inspection of agent workspace/session state.

## Facts
- Python script written to /tmp/ldb.py then executed via hermes_tools.terminal
- Searched .ldb/.log files for keys: hermes.desktop.workspace-cwd, hermes.desktop.showAllProfiles, jectScope, hermes.desktop.sessionTiles.v
- Found files: 012640.ldb, 036654.ldb, 036657.log, MANIFEST-029716
- hermes.desktop.showAllProfiles -> true in 036657.log
- hermes.desktop.sessionTiles.v -> v2 in multiple files
- jectScope chunks contain fragments: __all_pro, reviewOpen, reasoning.collapsedByDefault, Commit
- hermes.desktop.workspace-cwd present in 012640.ldb, 036654.ldb, MANIFEST-029716

## Concepts
- LevelDB
- key-value storage
- Hermes local storage
- binary key scanning

## Files
- `/tmp/ldb.py`
- `~/Library/Application Support/Hermes/Local Storage/leveldb`

_Importance: 5 · Confidence: 1_
