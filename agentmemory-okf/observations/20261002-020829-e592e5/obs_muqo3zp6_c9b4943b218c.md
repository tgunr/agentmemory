---
type: CommandRun
title: Ranch profile emptiness and database check
description: Terminal diagnostic of ~/.hermes/profiles/ranch contents, SQLite tables, and config settings
resource: agentmemory://observation/obs_muqo3zp6_c9b4943b218c
tags: ["Hermes agent profiles", "SQLite project database", "config.yaml model provider settings", "CLI diagnostic command", "commandrun"]
timestamp: 2026-10-02T07:54:57.784667+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 3
confidence: 1
---
# Summary

A terminal diagnostic rechecked the ranch profile and found that its projects and sessions directories are empty, while cron, memories, skills, and plugins contain data. The projects database has no project rows, and the state database lacks a projects table, so the profile is partially populated and the database schema should not be assumed to match.

## Facts
- ranch/projects has 0 entries and ranch/sessions has 0 entries.
- ranch/cron has 4 entries, ranch/memories has 2, ranch/skills has 40, and ranch/plugins has 1.
- profiles/ranch/projects.db contains 0 rows in the projects table.
- A query for the projects table in profiles/ranch/state.db failed with a parse error: no such table: projects.
- profiles/ranch/config.yaml has model default kilo-auto/balanced with provider kilocode at the top-level model settings.
- profiles/ranch/config.yaml also lists other providers including apple-fm, kilocode, and auto, and contains 1027 non-empty lines.
- The terminal command exited with code 0.

## Concepts
- Hermes agent profiles
- SQLite project database
- config.yaml model provider settings
- CLI diagnostic command

## Files
- `profiles/ranch/config.yaml`
- `profiles/ranch/projects.db`
- `profiles/ranch/state.db`

_Importance: 3 · Confidence: 1_
