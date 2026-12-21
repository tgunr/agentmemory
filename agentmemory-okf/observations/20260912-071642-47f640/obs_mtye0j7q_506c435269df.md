---
type: CommandRun
title: Searched Hermes LevelDB storage for turn journal ID
description: Searched LevelDB .log/.ldb files for timestamp ID 20260912_071642_47f640
resource: agentmemory://observation/obs_mtye0j7q_506c435269df
tags: ["LevelDB", "Hermes local storage", "inflightTurnJournal", "transcript-tail", "turn journal", "commandrun"]
timestamp: 2026-09-12T12:54:47.355981+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 4
confidence: 1
---
# Summary

A terminal command searched Hermes' LevelDB local storage files for a specific timestamp ID. The ID was found in multiple storage files across turn journal and transcript-tail records, confirming that turn data for that session exists in the local LevelDB database.

## Facts
- Command searched *.log and *.ldb files in Hermes LevelDB directory for ID "20260912_071642_47f640"
- Found hermes.desktop.inflightTurnJournal.v2:20260912_071642_47f640 in 018840.log line 3
- Found hermes.transcript-tail.v2 with ["local","default","20260912_071642_47f640"] in 018839.ldb line 1326
- Found hermes.desktop.inflightTurnJournal.v2:20260912_071642_47f640 in 018841.ldb line 2
- Working directory: /Users/davec/Library/Application Support/Hermes/Local Storage/leveldb

## Concepts
- LevelDB
- Hermes local storage
- inflightTurnJournal
- transcript-tail
- turn journal

## Files
- `/Users/davec/Library/Application Support/Hermes/Local Storage/leveldb`

_Importance: 4 · Confidence: 1_
