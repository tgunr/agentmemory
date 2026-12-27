---
type: CommandRun
title: Queried project metadata from Hermes profile databases
description: Ran sqlite3 against ~/.hermes/profiles/{personal,shop}/projects.db to dump project fields
resource: agentmemory://observation/obs_muqoa318_4abe2148b757
tags: ["SQLite database", "project metadata", "profile database", "commandrun"]
timestamp: 2026-10-02T07:59:42.042812+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 3
confidence: 1
---
# Summary

Executed a terminal command to inspect project metadata from two Hermes profile SQLite databases. The query confirmed the projects table schema and revealed four projects across personal and shop profiles, all lacking descriptive metadata and none archived.

## Facts
- Two profiles queried: personal and shop, each with a projects.db SQLite database under ~/.hermes/profiles/
- Personal projects: recipies (created_at 1784462639) and banking (created_at 1787830520)
- Shop projects: 3d-prints (created_at 1784391256) and 3d-prints-sharpwheel (created_at 1784391340)
- All projects have empty description, icon, color, and board_slug fields; none are archived (archived: 0)
- Command exited with code 0 and produced no errors

## Concepts
- SQLite database
- project metadata
- profile database

## Files
- `~/.hermes/profiles/personal/projects.db`
- `~/.hermes/profiles/shop/projects.db`

_Importance: 3 · Confidence: 1_
