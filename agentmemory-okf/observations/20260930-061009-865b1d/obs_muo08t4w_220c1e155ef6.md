---
type: CommandRun
title: DXF project directory and Hermes project meta inspected
description: Terminal listing of /Users/davec/Desktop/DXF plus sqlite3 query of ~/.hermes/projects.db
resource: agentmemory://observation/obs_muo08t4w_220c1e155ef6
tags: ["sqlite3", "project metadata", "DXF project directory", "Hermes database", "commandrun"]
timestamp: 2026-09-30T11:11:19.420396+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 5
confidence: 1
---
# Summary

A terminal command listed the DXF project directory on the desktop and queried the Hermes projects database. The listing revealed a DXF conversion workspace with multiple sub-projects and generated output directories, while the database shows the active project ID and a disabled repo discovery policy. This establishes the current project context and metadata state.

## Facts
- Directory /Users/davec/Desktop/DXF contains Document.dxf, Document_digest.json, Document_verdict.json, project.yml, and subdirs Fixtures, Samples, dxf-out, dxf-quicklook, image-classifier, imgtagplus, inlay-colorizer
- SQLite database ~/.hermes/projects.db has table project_meta(key TEXT PRIMARY KEY, value TEXT)
- project_meta contains active_id=p_770c6748 and repo_discovery_policy={"enabled":false,"exclude_paths":[],"roots":[]}
- The dxf-out directory is large (13449 entries)

## Concepts
- sqlite3
- project metadata
- DXF project directory
- Hermes database

## Files
- `/Users/davec/Desktop/DXF`
- `/Users/davec/Desktop/DXF/project.yml`
- `~/.hermes/projects.db`

_Importance: 5 · Confidence: 1_
