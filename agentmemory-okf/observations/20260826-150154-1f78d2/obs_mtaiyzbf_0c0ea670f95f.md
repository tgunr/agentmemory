---
type: FileRead
title: Bulk profile migration reference loaded
description: Loaded session-transfer reference for consolidating an entire Hermes profile into another
resource: agentmemory://observation/obs_mtaiyzbf_0c0ea670f95f
tags: ["Hermes profile migration", "SQLite state.db message migration", "message ID remapping", "FTS rebuild", "projects.db tables", "cross-profile file guard", "terminal heredoc ampersand blocking", "fileread"]
timestamp: 2026-08-26T20:07:04.776452+00:00
source: agentmemory
session_id: 20260826_150154_1f78d2
importance: 3
confidence: 1
---
# Summary

The agent loaded the session-transfer bulk profile migration reference for Hermes profile consolidation. The document details migrating multiple databases, directories, and config files while warning about silent message drops, FTS index issues, bad backup timing, projects.db table scope, cross-profile file guards, and terminal ampersand rejection. This matters because naive raw inserts can lose data or leave search indexes stale.

## Facts
- The reference covers migrating a full Hermes profile, including multiple databases, directories, and config files, when merging or consolidating profiles.
- Critical components are sessions and messages in source and destination state.db, FTS indexes messages_fts and messages_fts_trigram, and projects plus project_folders in projects.db; workspace directories are high priority, skills and user memory or config-related files are medium or low, and config.yaml should be reviewed manually instead of overwritten.
- Message ID collision is the most common failure: independent AUTOINCREMENT ranges can overlap, and raw INSERT OR IGNORE can silently drop messages. Check destination MAX(id) in messages and source minimum ID; if source minimum is less than or equal to destination maximum, add offset destination maximum minus source minimum plus one to all source message IDs.
- Timestamp-based session IDs such as 20260705_091739_45ea46 can collide; use INSERT OR IGNORE on sessions but verify no sessions were dropped.
- After bulk inserts, run FTS rebuilds for messages_fts and messages_fts_trigram even though auto-triggers should fire on INSERT.
- Create .pre-cnc-migration.bak backups of target databases before migration; a prior failure backed up mid-migration after sessions but before messages, producing an incorrect before count.
- projects.db contains projects, project_folders, project_meta, and discovered_repos; migrate at least projects and project_folders using INSERT OR REPLACE for folders for path-based dedup and INSERT OR IGNORE for projects for id-based dedup.
- write_file to another profile memory path is blocked by the cross-profile guard; use terminal cat or tee to bypass, or write_file with cross_profile true after explicit user direction.
- The terminal tool rejects commands containing ampersand, including heredocs with shell variables or logic using ampersand, so a workaround is needed for such scripts.

## Concepts
- Hermes profile migration
- SQLite state.db message migration
- message ID remapping
- FTS rebuild
- projects.db tables
- cross-profile file guard
- terminal heredoc ampersand blocking

## Files
- `references/bulk-profile-migration.md`

_Importance: 3 · Confidence: 1_
