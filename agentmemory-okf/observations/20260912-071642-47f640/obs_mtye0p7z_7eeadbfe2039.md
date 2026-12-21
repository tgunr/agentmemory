---
type: discovery
title: Hermes app LevelDB state keys discovered
description: Inspected ~/Library/Application Support/Hermes/"Local Storage"/leveldb
resource: agentmemory://observation/obs_mtye0p7z_7eeadbfe2039
tags: ["LevelDB local storage", "Hermes app state", "key-value persistence", "アプリケーション状態", "discovery"]
timestamp: 2026-09-12T12:54:55.134403+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

Explored the Hermes application's LevelDB local storage to uncover persisted state keys. The scan revealed desktop UI/session state, workspace configuration, inflight turn journaling, and transcript tail keys across v1 and v2 schema versions. This gives insight into how Hermes persists user session, workspace, and transcript data locally.

## Facts
- Command listed LevelDB files (.ldb, .log, MANIFEST, CURRENT, LOCK) in Hermes local storage directory
- Extracted unique keys prefixed with hermes.desktop.*, hermes.transcript-tail.v1, hermes.transcript-tail.v2
- Notable keys: hermes.desktop.agentsGroupedByWorkspace, hermes.desktop.inflightTurnJournal.v2, hermes.desktop.sessionTiles.v2, hermes.desktop.workspace-cwd, hermes.desktop.workspaceOrder
- Transcript keys found: hermes.transcript-tail.v1 and hermes.transcript-tail.v2
- Files range from Jul 17 to Sep 12 2026, indicating active recent usage

## Concepts
- LevelDB local storage
- Hermes app state
- key-value persistence
- アプリケーション状態

## Files
- `~/Library/Application Support/Hermes/"Local Storage"/leveldb`

_Importance: 5 · Confidence: 1_
