---
type: file_edit
title: Update session migration and profile consolidation documentation
description: Refining data integrity and retirement procedures
resource: agentmemory://observation/obs_mxmwx6yz_68764cf266a1
tags: ["SQLite FTS rebuild", "Data migration integrity", "Profile retirement workflow", "Unique constraint handling", "Full Text Search (FTS)", "file_edit"]
timestamp: 2026-12-14T06:49:39.467027+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 6
confidence: 1
---
# Summary

The documentation for session migration and profile consolidation was updated to include critical data integrity steps. These include handling unique title constraints, rebuilding FTS indexes, performing integrity checks, and following a safer "copy-then-move" retirement pattern to prevent data loss.

## Facts
- Added warning that `sessions.title` is UNIQUE and requires pre-uniquification to prevent batch insert failures.
- Added instruction to rebuild FTS (Full Text Search) using `insert into messages_fts(messages_fts) values('rebuild');` after bulk migrations.
- Mandated `pragma integrity_check` on target databases before concluding migrations.
- Updated retirement workflow: copy sessions to target first, then move profile directory to `~/.hermes/_retired/` using `mv` instead of `hermes profile delete`.
- Noted that the Hermes gateway will automatically recreate an empty skeleton directory for retired profiles.
- Added guidance to check `~/.hermes/config.yaml` to verify adapter status (e.g., Telegram) as root config can override worker profile settings.

## Concepts
- SQLite FTS rebuild
- Data migration integrity
- Profile retirement workflow
- Unique constraint handling
- Full Text Search (FTS)

## Files
- `references/session-profile-migration.md`
- `references/profile-consolidation.md`

_Importance: 6 · Confidence: 1_
