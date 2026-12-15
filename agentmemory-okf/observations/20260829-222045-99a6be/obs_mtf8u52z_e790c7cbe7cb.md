---
type: CommandRun
title: Delete project p_40415cbd from SQLite database
description: Removing a specific project and its folder associations from the local Hermes project database
resource: agentmemory://observation/obs_mtf8u52z_e790c7cbe7cb
tags: ["SQLite database management", "relational data cleanup", "project metadata management", "commandrun"]
timestamp: 2026-08-30T03:22:13.684921+00:00
source: agentmemory
session_id: 20260829_222045_99a6be
importance: 5
confidence: 1
---
# Summary

The user executed a manual SQL cleanup to remove a specific project entry and its associated folder mappings from the local project database. A verification query was run to ensure other projects, such as 'agentmemory', remained intact and unaffected.

## Facts
- Target project ID: p_40415cbd
- Database path: $HOME/.hermes/profiles/ai/projects.db
- Operations: Deleted entries from project_folders and projects tables
- Verification query shows project 'agentmemory' (ID ec1fdb9f...) still exists in the database

## Concepts
- SQLite database management
- relational data cleanup
- project metadata management

## Files
- `~/.hermes/profiles/ai/projects.db`

_Importance: 5 · Confidence: 1_
