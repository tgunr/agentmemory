---
type: CommandRun
title: Searched Hermes LevelDB snapshots for lastSessionId keys
description: Scanned /tmp/hermes-ls-snapshot/* for hermes.desktop.lastSessionId entries and adjacent ASCII values
resource: agentmemory://observation/obs_mtye8qzf_ebd313dda92d
tags: ["LevelDB", "Hermes desktop", "lastSessionId", "session persistence", "key-value storage", "commandrun"]
timestamp: 2026-09-12T13:01:10.679887+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

Executed Python code to scan Hermes desktop LevelDB snapshot files for lastSessionId-related keys. Found multiple session identifiers and profile-scoped keys in MANIFEST-000001, revealing active session data such as composer drafts, inflight turn journals, devtools state, and transcript tails dated 20260824/20260826. Remote session keys pointing to 127.0.0.1:56735 were also present, indicating local development server integration.

## Facts
- Script searched all files in /tmp/hermes-ls-snapshot/* using glob, reading raw bytes and locating b'hermes.desktop.lastSessionId' occurrences
- Output from MANIFEST-000001 shows keys including plain hermes.desktop.lastSessionId, profile.default, profile.develop, and remote.http%3A%2F%2F127.0.0.1%3A56735.default variants
- Adjacent ASCII values extracted include composer-drafts, inflightTurnJournal, devtools, lastSessionId, transcript-tail, 20260824, 20260826, update-toast-snooze-
- Output was truncated after ~30 lines, indicating many more matches exist across the snapshot
- Parsing approach: key read until null/0x01 byte, then variable-length value region scanned for ASCII runs of 8+ chars

## Concepts
- LevelDB
- Hermes desktop
- lastSessionId
- session persistence
- key-value storage

## Files
- `/tmp/hermes-ls-snapshot/MANIFEST-000001`
- `/tmp/hermes-ls-snapshot/*`

_Importance: 5 · Confidence: 1_
