---
type: CommandRun
title: Verified projects.db parent_id migration and reads
description: Hermes CLI project DB schema check using a temporary copy
resource: agentmemory://observation/obs_mwurg0i7_db45e8a7e352
tags: ["SQLite schema migration", "project parent hierarchy", "hermes_cli.projects_db", "HERMES_PROJECT_FILE environment variable", "commandrun"]
timestamp: 2026-11-24T13:58:46.927747+00:00
source: agentmemory
session_id: local-3537f260e4f3f65824c47235144d8755353fc134eeab7fe15a70309f98a67d8d
importance: 4
confidence: 1
---
# Summary

The command verified that the projects table schema includes parent_id and that existing project rows read successfully with null parent values. This validates a migration for project hierarchies without modifying the original database.

## Facts
- Copied ~/.hermes/projects.db to /tmp/hermes-verify-projects-test.db before testing.
- Set HERMES_HOME=/tmp and HERMES_PROJECT_FILE=/tmp/hermes-verify-projects-test.db and ran a Python check from hermes_cli.projects_db.
- PRAGMA table_info(projects) returned columns: id, slug, name, description, icon, color, board_slug, primary_path, parent_id, created_at, archived.
- Asserted parent_id exists and all listed projects had parent_id=None; command exited 0 with migration + read OK.

## Concepts
- SQLite schema migration
- project parent hierarchy
- hermes_cli.projects_db
- HERMES_PROJECT_FILE environment variable

## Files
- `~/.hermes/projects.db`
- `/tmp/hermes-verify-projects-test.db`

_Importance: 4 · Confidence: 1_
