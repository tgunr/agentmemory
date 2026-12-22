---
type: FileRead
title: View skill: session-transfer bulk profile migration reference
description: references/bulk-profile-migration.md
resource: agentmemory://observation/obs_mtbzulcw_0e29f2d33201
tags: ["Bulk profile migration", "Hermes profile consolidation", "Message ID collision remapping", "FTS index rebuild", "Cross-profile safety guard", "fileread"]
timestamp: 2026-08-27T20:47:19.688906+00:00
source: agentmemory
session_id: 20260827_150001_a33599
importance: 3
confidence: 1
---
# Summary

The agent viewed the "session-transfer" skill document, which is a reference guide for bulk profile-to-profile migration in Hermes. It details inventory of components to migrate, critical pitfalls like message ID collisions and FTS index handling, and remediation steps including Python ID offset remapping and SQL FTS rebuilds. This provides the procedural reference needed when consolidating or merging profiles.

## Facts
- Skill "session-transfer" read from references/bulk-profile-migration.md
- Reference covers consolidating an entire Hermes profile into another profile
- Components to migrate: state.db (sessions/messages tables), projects.db, workspace/, skills/, memories/USER.md & MEMORY.md, projects.yaml, SOUL.md, config.yaml
- Critical pitfall: message ID collision from independent AUTOINCREMENT; fix by offsetting source IDs past destination MAX(id)
- Session ID overlap handled with INSERT OR IGNORE on sessions table, then verify no drops
- FTS tables messages_fts and messages_fts_trigram rebuilt via INSERT ... VALUES('rebuild')
- Create .pre-cnc-migration.bak copies of target DBs before migration, not during
- projects.db tables: projects, project_folders, project_meta, discovered_repos; use INSERT OR REPLACE for folders, INSERT OR IGNORE for projects
- Cross-profile guard blocks write_file to another profile's memory path; use terminal cat/tee or write_file(cross_profile=True)

## Concepts
- Bulk profile migration
- Hermes profile consolidation
- Message ID collision remapping
- FTS index rebuild
- Cross-profile safety guard

## Files
- `references/bulk-profile-migration.md`

_Importance: 3 · Confidence: 1_
