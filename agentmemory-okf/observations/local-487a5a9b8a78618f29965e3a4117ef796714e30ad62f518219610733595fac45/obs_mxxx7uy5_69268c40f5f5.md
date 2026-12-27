---
type: CommandRun
title: session_search for "powder coat" returned project setup results
description: Post-tool-call output from session_search with limit 10
resource: agentmemory://observation/obs_mxxx7uy5_69268c40f5f5
tags: ["session_search", "Hermes Desktop Projects", "project-new skill", "SQLite project registry", "CO2 laser cutting parameters", "commandrun"]
timestamp: 2026-12-21T23:43:25.037709+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 5
confidence: 1
---
# Summary

A session_search for "powder coat" returned historical sessions, including laser cutting parameters for balsa and a session that invoked the project-new skill. The output documents the Hermes Desktop Projects scaffold backed by a SQLite registry at ~/.hermes/projects.db, relevant for project workspace setup.

## Facts
- Tool session_search ran with query "powder coat" (expanded to "powder OR coat"), mode discover, detail adaptive, limit 10; status ok, duration 123 ms
- Results included a session about cutting 1.6 mm balsa on an X20P3 80 W CO2 laser with recommended power 18–35%, speed 20–50 mm/s, single pass, low air assist
- Results included a session invoking the "project-new" skill v2.0.0 for creating a new project workspace in Hermes Desktop Projects
- Canonical project registry is ~/.hermes/projects.db (SQLite) with tables projects, project_folders, project_meta
- projects table columns: id, slug, name, description, primary_path, parent_id, archived; nesting via parent_id

## Concepts
- session_search
- Hermes Desktop Projects
- project-new skill
- SQLite project registry
- CO2 laser cutting parameters

## Files
- `~/.hermes/projects.db`

_Importance: 5 · Confidence: 1_
