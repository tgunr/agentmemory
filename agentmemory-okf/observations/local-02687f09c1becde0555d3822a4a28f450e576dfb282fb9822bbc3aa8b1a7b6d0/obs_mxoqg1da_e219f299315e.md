---
type: discovery
title: Inspect Hermes projects database
description: Querying SQLite database for project metadata and repository locations
resource: agentmemory://observation/obs_mxoqg1da_e219f299315e
tags: ["SQLite database", "project metadata", "file system mapping", "discovery"]
timestamp: 2026-12-15T13:23:53.710255+00:00
source: agentmemory
session_id: local-02687f09c1becde0555d3822a4a28f450e576dfb282fb9822bbc3aa8b1a7b6d0
importance: 4
confidence: 1
---
# Summary

The user executed a shell command to inspect the schema and content of the Hermes project database. This revealed the structure of project management within the system and the physical file system paths associated with various active projects.

## Facts
- Database location: ~/.hermes/projects.db
- Tables found: discovered_repos, project_folders, project_meta, projects
- The database contains various project paths across /Users/davec, /Volumes/www, /Volumes/projects, and /Volumes/design
- Projects include: openwarp, dxf, crs-swag, develop, hermes, multiboard, factor, ctc, and others

## Concepts
- SQLite database
- project metadata
- file system mapping

## Files
- `~/.hermes/projects.db`

_Importance: 4 · Confidence: 1_
