---
type: Error
title: Skill creation failed due to batch file conflict
description: skill_manage tool rejected batch with multiple write_file ops on SKILL.md
resource: agentmemory://observation/obs_mu5hwymt_c1df708f92f6
tags: ["skill management", "batch operation conflict", "Texas landlord-tenant law", "Apple Messages evidence extraction", "SQLite chat.db", "error"]
timestamp: 2026-09-17T12:18:22.412196+00:00
source: agentmemory
session_id: 20260913_133442_df14f6
importance: 4
confidence: 1
---
# Summary

A skill_manage create operation for the texas-landlord-tenant skill failed because the batch contained multiple operations touching SKILL.md, violating the single destructive operation per file per batch rule. The skill documents Texas landlord-tenant eviction workflows including 3-day pay-or-vacate notices, SQLite extraction of Apple Messages from chat.db, and court filing guidance for Montgomery County Justice Court.

## Facts
- Skill name: texas-landlord-tenant
- Error: operations[1] write_file on 'SKILL.md' — earlier op in same batch already touched that file
- Constraint: only one destructive op (write_file/remove_file/full rewrite) per file per batch
- Skill covers Texas eviction notices, Apple Messages evidence, Montgomery County Justice Court filings
- Source database: /Users/davec/Library/Messages/chat.db with Apple epoch correction
- Output directory: /Users/davec/Downloads/ as markdown files

## Concepts
- skill management
- batch operation conflict
- Texas landlord-tenant law
- Apple Messages evidence extraction
- SQLite chat.db

## Files
- `SKILL.md`
- `/Users/davec/Library/Messages/chat.db`

_Importance: 4 · Confidence: 1_
