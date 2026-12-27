---
type: FileRead
title: Viewed bulk profile migration reference
description: skill_view on references/bulk-profile-migration.md (session-transfer)
resource: agentmemory://observation/obs_mtbyk3b0_6d689d704e53
tags: ["bulk profile migration", "Hermes profile consolidation", "session-transfer", "database migration", "message ID collision remapping", "FTS index rebuild", "cross-profile write guard", "fileread"]
timestamp: 2026-08-27T20:11:10.138348+00:00
source: agentmemory
session_id: 20260827_150001_a33599
importance: 5
confidence: 1
---
# Summary

The agent retrieved the bulk profile-to-profile migration reference from the session-transfer skill. This document details how to consolidate an entire Hermes profile into another, listing all components to migrate, their priority, and critical pitfalls such as message ID collisions, session overlaps, and FTS index rebuilding. The information is essential for safely performing profile consolidation operations.

## Facts
- Reference file: references/bulk-profile-migration.md
- Skill name: session-transfer
- Full profile migration covers sessions/messages, FTS indexes, projects, workspace dirs, skills, user profile, memory notes, projects YAML, SOUL.md, and config
- Critical pitfalls include message ID collision from AUTOINCREMENT ranges, session ID overlap, FTS auto-triggers vs manual rebuild, backup timing, projects.db multi-table migration, cross-profile write guards, and heredoc & false positives
- Migration fix for ID collision: offset source message IDs by (dst MAX id - src MIN id + 1)
- projects.db requires migrating at minimum projects and project_folders tables
- Backups must be created before migration, not during, to preserve correct pre-migration state

## Concepts
- bulk profile migration
- Hermes profile consolidation
- session-transfer
- database migration
- message ID collision remapping
- FTS index rebuild
- cross-profile write guard

## Files
- `references/bulk-profile-migration.md`

_Importance: 5 · Confidence: 1_
