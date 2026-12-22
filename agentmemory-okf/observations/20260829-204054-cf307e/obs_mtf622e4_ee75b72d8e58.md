---
type: CommandRun
title: Searched Hermes LevelDB for davec/Volumes/davec/Home references
description: Ran strings/grep on Local Storage/leveldb files in Application Support/Hermes
resource: agentmemory://observation/obs_mtf622e4_ee75b72d8e58
tags: ["LevelDB storage inspection", "strings and grep command-line search", "Hermes application data", "commandrun"]
timestamp: 2026-08-30T02:04:24.599578+00:00
source: agentmemory
session_id: 20260829_204054_cf307e
importance: 2
confidence: 1
---
# Summary

Executed a fast strings-based search through Hermes' Local Storage leveldb files to find references to the davec/Volumes/davec/Home path and Home workspace entries. The search returned zero matches for both queries, indicating no such workspace path or Home entry exists in the leveldb storage.

## Facts
- Working directory: ~/Library/Application Support/Hermes
- Searched leveldb files with strings -n 4 for 'volumes/davec' (case-insensitive)
- Count of matches: 0
- Searched for '"Home"' workspace entries; no matches returned
- Exit code: 0, no errors

## Concepts
- LevelDB storage inspection
- strings and grep command-line search
- Hermes application data

## Files
- `~/Library/Application Support/Hermes/Local Storage/leveldb/`

_Importance: 2 · Confidence: 1_
