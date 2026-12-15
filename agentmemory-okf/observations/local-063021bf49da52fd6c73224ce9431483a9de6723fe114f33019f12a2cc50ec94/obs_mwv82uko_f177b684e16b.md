---
type: FileRead
title: Read projects_db.py
description: Examining Project data model and loading logic
resource: agentmemory://observation/obs_mwv82uko_f177b684e16b
tags: ["dataclass", "sqlite3", "serialization", "data modeling", "fileread"]
timestamp: 2026-11-24T21:44:26.184002+00:00
source: agentmemory
session_id: local-063021bf49da52fd6c73224ce9431483a9de6723fe114f33019f12a2cc50ec94
importance: 4
confidence: 1
---
# Summary

The agent read a segment of projects_db.py to understand how Project entities are structured and instantiated from the SQLite database. This provides insight into the schema and the relationship between projects and folders.

## Facts
- The Project class is defined as a @dataclass.
- Project fields include id, slug, name, created_at, description, icon, color, board_slug, primary_path, parent_id, archived, and folders.
- The _load_project function materializes a Project object by querying the project_folders table from a SQLite connection.
- The Project.to_dict method handles serialization including nested folder objects.

## Concepts
- dataclass
- sqlite3
- serialization
- data modeling

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/projects_db.py`

_Importance: 4 · Confidence: 1_
