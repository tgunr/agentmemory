---
type: FileRead
title: Bulk Profile-to-Profile Migration Reference
description: Read Hermes bulk profile migration reference document
resource: agentmemory://observation/obs_mtcmn96y_5e0c5eaa6e63
tags: ["database migration", "message ID remapping", "FTS index rebuild", "cross-profile write guard", "profile consolidation", "fileread"]
timestamp: 2026-08-28T07:25:28.519551+00:00
source: agentmemory
session_id: 20260827_150001_a33599
importance: 5
confidence: 1
---
# Summary

Read the bulk profile-to-profile migration reference markdown file. It documents which components to migrate between Hermes profiles, critical pitfalls like message ID collisions and session overlaps, FTS rebuild procedures, backup requirements, and cross-profile write guards.

## Facts
- Migrating a full Hermes profile involves state.db (sessions, messages tables), projects.db (projects, project_folders tables), workspace dirs, skills, memories, projects.yaml, SOUL.md, and config.yaml
- Critical pitfall: message ID collision from AUTOINCREMENT ranges; fix by checking MAX(id) on destination and applying an offset to source message IDs before insert
- Session IDs can collide on identical timestamps; use INSERT OR IGNORE on sessions table and verify no sessions were dropped
- FTS indexes messages_fts and messages_fts_trigram have auto-triggers but should be manually rebuilt after bulk insert using INSERT INTO ... VALUES('rebuild')
- Create .pre-cnc-migration.bak backups of target DBs before migration, not during, to preserve correct before-state counts
- Cross-profile write_file to memory paths is blocked; use terminal with cat > or tee, or write_file(cross_profile=True) after explicit user direction

## Concepts
- database migration
- message ID remapping
- FTS index rebuild
- cross-profile write guard
- profile consolidation

## Files
- `/Users/davec/.hermes/skills/rare/session-transfer/references/bulk-profile-migration.md`

_Importance: 5 · Confidence: 1_
