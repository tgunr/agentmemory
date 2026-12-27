---
type: CommandRun
title: Queried Hermes projects database and listed /Volumes/projects
description: Terminal command run via sqlite3 against ~/.hermes/projects.db
resource: agentmemory://observation/obs_mxhqpqiq_62db9afc98d1
tags: ["SQLite database query", "project hierarchy", "Hermes project database", "commandrun"]
timestamp: 2026-12-10T15:57:02.978992+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 3
confidence: 1
---
# Summary

A terminal command queried the Hermes projects SQLite database to enumerate all projects with their paths and parent relationships, then listed the /Volumes/projects directory. The output reveals a multi-volume project organization with nested sub-projects under Equipment, Designs, Software, and other parent projects. This matters for understanding the project structure that Hermes manages.

## Facts
- Query selected id, slug, name, primary_path, parent_id, archived from projects table ordered by parent then name
- 22 projects returned, including archived projects CRS Swag (p_23ec8d8b) and Eviction (p_d2874158)
- Hierarchical relationships exist: Laser under Designs (p_57da9a23), Onefinity and P3 under Equipment (p_4862a180), Xtool Studio under Software (p_16507e75)
- /Volumes/projects directory exists with drwx------ permissions owned by davec:staff
- Command completed successfully (exit_code 0, duration 1463ms)

## Concepts
- SQLite database query
- project hierarchy
- Hermes project database

## Files
- `~/.hermes/projects.db`
- `/Volumes/projects`

_Importance: 3 · Confidence: 1_
