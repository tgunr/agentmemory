---
type: discovery
title: Hermes project SQLite databases and config checked
description: execute_code scanned ~/.hermes for project databases and printed table names
resource: agentmemory://observation/obs_mtai86rv_8d0da1a50363
tags: ["SQLite schema inspection", "Hermes agent profiles", "project metadata tables", "config.yaml existence check", "discovery"]
timestamp: 2026-08-26T19:46:14.729555+00:00
source: agentmemory
session_id: 20260826_144317_c5c4b2
importance: 5
confidence: 1
---
# Summary

An execute_code script searched for Hermes project SQLite databases across the user's home and profile directories and verified that config.yaml exists. The databases share a four-table schema involving projects, project folders, project metadata, and discovered repos, which may help map project relationships, but the config contents were not inspected.

## Facts
- Scanned /Users/davec for ~/.hermes/**/projects*.db and ~/.hermes/**/*project*.db.
- Found /Users/davec/.hermes/projects.db plus per-profile databases under /Users/davec/.hermes/profiles/ for personal, develop, ranch, shop, default, ai, cc, ollama, and systems.
- Candidate paths were duplicated in the output, but every inspected projects.db reported the same tables: projects, project_folders, project_meta, discovered_repos.
- /Users/davec/.hermes/config.yaml exists; only existence was checked, and its contents were not read.
- Command exited with code 0 after 13.41 seconds and captured 2821 bytes of stdout without truncation.

## Concepts
- SQLite schema inspection
- Hermes agent profiles
- project metadata tables
- config.yaml existence check

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/projects.db`
- `/Users/davec/.hermes/profiles/personal/projects.db`

_Importance: 5 · Confidence: 1_
