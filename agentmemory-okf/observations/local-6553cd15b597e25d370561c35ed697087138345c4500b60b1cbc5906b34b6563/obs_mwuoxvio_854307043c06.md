---
type: FileRead
title: Read Bulk Profile Migration Reference
description: Accessing documentation for consolidating Hermes profiles
resource: agentmemory://observation/obs_mwuoxvio_854307043c06
tags: ["database migration", "ID collision remapping", "FTS index rebuilding", "bulk data transfer", "profile consolidation", "fileread"]
timestamp: 2026-11-24T12:48:41.424430+00:00
source: agentmemory
session_id: local-6553cd15b597e25d370561c35ed697087138345c4500b60b1cbc5906b34b6563
importance: 7
confidence: 1
---
# Summary

The agent read a technical reference guide for performing bulk profile-to-profile migrations in Hermes. This document outlines the necessary components to migrate, common pitfalls like ID collisions and session overlaps, and safety procedures like FTS rebuilding and pre-migration backups.

## Facts
- Migration involves moving sessions, messages, FTS indexes, projects, workspace dirs, skills, and user memories.
- Critical risk: Message ID collisions due to independent AUTOINCREMENT ranges require remapping via offset.
- Critical risk: Text-based Session ID overlaps; verify no sessions are dropped during INSERT OR IGNORE.
- FTS indexes (messages_fts, messages_fts_trigram) should be rebuilt after bulk inserts using 'rebuild' command.
- Mandatory step: Create .pre-cnc-migration.bak backups of target DBs BEFORE starting migration.

## Concepts
- database migration
- ID collision remapping
- FTS index rebuilding
- bulk data transfer
- profile consolidation

## Files
- `/Users/davec/.hermes/skills/rare/session-transfer/references/bulk-profile-migration.md`

_Importance: 7 · Confidence: 1_
