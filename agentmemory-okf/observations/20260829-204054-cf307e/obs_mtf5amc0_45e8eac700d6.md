---
type: CommandRun
title: Inspected jo/projects.db schema and Hermes support directory
description: Terminal command run by user davec on 2026-08-30
resource: agentmemory://observation/obs_mtf5amc0_45e8eac700d6
tags: ["SQLite database schema inspection", "Hermes application support directory", "commandrun"]
timestamp: 2026-08-30T01:43:04.076060+00:00
source: agentmemory
session_id: 20260829_204054_cf307e
importance: 3
confidence: 1
---
# Summary

The agent ran a terminal command to inspect the SQLite database at /Users/davec/jo/projects.db, listing its tables and attempting to read projects and project_folders rows, which came back empty. It also enumerated the Hermes application support directory tree and confirmed that /Users/davec/davec does not exist. This was exploratory investigation of project database state and Hermes installation layout.

## Facts
- Database /Users/davec/jo/projects.db contains tables: discovered_repos, project_folders, project_meta, projects
- SELECT id, name, slug, primary_path FROM projects returned no rows
- SELECT project_id, path, label, is_primary FROM project_folders returned no rows
- Hermes app support directory exists at ~/Library/Application Support/Hermes with blob_storage, DawnGraphiteCache, Session Storage, GPUCache, Cache, Preferences subdirectories
- /Users/davec/davec does not exist

## Concepts
- SQLite database schema inspection
- Hermes application support directory

## Files
- `/Users/davec/jo/projects.db`
- `/Users/davec/Library/Application Support/Hermes`

_Importance: 3 · Confidence: 1_
