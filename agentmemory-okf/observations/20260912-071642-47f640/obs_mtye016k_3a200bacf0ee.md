---
type: CommandRun
title: Hermes local storage LevelDB session key scan
description: Inspected ~/Library/Application Support/Hermes/Local Storage/leveldb/ for session artifacts
resource: agentmemory://observation/obs_mtye016k_3a200bacf0ee
tags: ["LevelDB", "Hermes", "session storage", "strings scan", "local storage", "commandrun"]
timestamp: 2026-09-12T12:54:23.990903+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 4
confidence: 1
---
# Summary

Ran a terminal command to enumerate Hermes' LevelDB local storage files and extract strings matching session/active/selected keywords. The scan revealed multiple session metadata keys and a JSON blob of session owner hints with dated entries, indicating persistent session state stored in LevelDB tables and logs.

## Facts
- Command listed LevelDB files in ~/Library/Application Support/Hermes/Local Storage/leveldb/ including .ldb, .log, CURRENT, LOCK, LOG, LOG.old, and MANIFEST-000001
- Largest files: 012640.ldb (2,204,411 bytes), 012641.ldb (1,487,641 bytes), MANIFEST-000001 (1,323,790 bytes)
- Strings scan matched session-related keys: sessionOwnerHints.v1, botChatSessions.v1, desktop-active-pro, et-overlay-active.v1, hermes.desktop.sessionSeenCounts, hermes.desktop.sessionTiles.v2, hermes.desktop.unreadFinishedSessions, ightRailActiveTab, selected-roster, SelectedPath, SessionId
- sessionOwnerHints.v1 contains JSON mapping timestamped IDs to notes, e.g. "20260814_055249_05a0a4":"restarted desktop, check now"
- Found session reference pattern "@session:`default/20260826_074003_574fea`" in stored data

## Concepts
- LevelDB
- Hermes
- session storage
- strings scan
- local storage

## Files
- `~/Library/Application Support/Hermes/Local Storage/leveldb/`

_Importance: 4 · Confidence: 1_
