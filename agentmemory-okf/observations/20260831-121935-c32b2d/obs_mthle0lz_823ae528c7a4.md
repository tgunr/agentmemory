---
type: discovery
title: Listed self-leveling-bed project dir and queried empty Hermes projects DB
description: Post-tool terminal inspection on 2026-08-31
resource: agentmemory://observation/obs_mthle0lz_823ae528c7a4
tags: ["SQLite database", "project registry", "Hermes profile", "directory listing", "discovery"]
timestamp: 2026-08-31T18:49:08.753450+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 3
confidence: 1
---
# Summary

The terminal command inspected a project directory and the Hermes default profile projects database. The directory is a standard project root with docs and config files, while the projects, project_folders, and project_meta tables are all empty, indicating no projects are registered in this Hermes profile.

## Facts
- Directory /Volumes/projects/Epoxy/projects/self-leveling-bed/ contains AGENTS.md, CHANGELOG.md, CONTRIBUTING.md, design, docs, examples, LICENSE, notes, pyproject.toml, README.md
- SQLite DB at ~/.hermes/profiles/default/projects.db: projects count = 0, project_folders count = 0
- Query select * from project_meta returned no rows
- Command exited with code 0, no errors

## Concepts
- SQLite database
- project registry
- Hermes profile
- directory listing

## Files
- `/Volumes/projects/Epoxy/projects/self-leveling-bed/`
- `~/.hermes/profiles/default/projects.db`

_Importance: 3 · Confidence: 1_
