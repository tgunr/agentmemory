---
type: CommandRun
title: Queried Hermes projects database to list project hierarchy
description: sqlite3 SELECT on ~/.hermes/projects.db showing top-level and all projects with parent/archived status
resource: agentmemory://observation/obs_mxvzo4cd_c61748b84140
tags: ["SQLite database query", "project hierarchy", "parent_id", "archived flag", "commandrun"]
timestamp: 2026-12-20T15:16:30.589375+00:00
source: agentmemory
session_id: local-8a11112dc285cc470846ba21763d715ff5fbd0babcca6a98c6a52ba34643e614
importance: 4
confidence: 1
---
# Summary

A terminal command queried the Hermes projects SQLite database to enumerate the project hierarchy. The output reveals 16 active top-level projects and 24 total projects including archived items and nested child projects under parents like Hermes, Designs, Products, Equipment, and Software. This provides a complete map of the user's project structure for the Hermes agent system.

## Facts
- Ran two sqlite3 queries against ~/.hermes/projects.db
- First query returned 16 non-archived top-level projects (parent_id IS NULL, archived=0)
- Second query returned 24 total projects with id, slug, name, primary_path, parent_id, archived columns
- Archived projects include CRS Swag (p_23ec8d8b) and Eviction (p_d2874158)
- Child project relationships observed: HermesAgent under Hermes, Laser under Designs, LaserUV under Products, Onefinity and P3 under Equipment, Xtool Studio under Software
- Command completed successfully in 1213ms with exit code 0 and no error

## Concepts
- SQLite database query
- project hierarchy
- parent_id
- archived flag

## Files
- `~/.hermes/projects.db`

_Importance: 4 · Confidence: 1_
