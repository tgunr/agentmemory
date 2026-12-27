---
type: FileRead
title: Read kanban card t_5dcb6595 implementation task
description: User tags CRUD, persistence, precedence, and scan feedback task
resource: agentmemory://observation/obs_mupzgh73_7c85b1b903e8
tags: ["tag CRUD", "4-tier precedence", "XMP metadata", "scan feedback", "image classification", "fileread"]
timestamp: 2026-10-01T20:24:49.932002+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 7
confidence: 1
---
# Summary

Kanban card t_5dcb6595 defines the implementation task for user-facing and API-driven tag CRUD on scanned assets, requiring persistence, validation, precedence handling, and analyzer feedback influence on future scans. Recovery is complete and the next step is implementation in the project fork.

## Facts
- Card t_5dcb6595: implement add/modify/delete for derived and user tags on scanned assets
- Persist user actions without losing original analyzer result; validate category names and asset IDs
- 4-tier precedence: user_confirmed > override > unvetted > derived; feedback artifacts at scan time
- Core modules: server.py (560 lines), tags.py (TagsDB + precedence), metadata.py (XMP write), scanner.py, app.py, tagger.py
- Tests: tests/test_server_tagging.py (failing TDD tests), conftest.py fixtures; env .venv pytest 9.1.1
- Next: tags CRUD in tags.py, persistence bridge in metadata.py, precedence in tagger.py, scan-sink wiring in scanner.py/server.py
- Project path: /Users/davec/Desktop/DXF/image-classifier; sibling task t_f8d7ce26 consumes produced artifacts

## Concepts
- tag CRUD
- 4-tier precedence
- XMP metadata
- scan feedback
- image classification

## Files
- `/tmp/card.txt`

_Importance: 7 · Confidence: 1_
