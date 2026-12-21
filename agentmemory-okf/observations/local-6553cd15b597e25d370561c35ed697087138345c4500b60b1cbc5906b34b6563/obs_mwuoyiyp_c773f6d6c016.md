---
type: CommandRun
title: Query Hermes projects.db for projects, folders, and metadata
description: sqlite3 inspection of ~/.hermes/projects.db succeeded with exit code 0
resource: agentmemory://observation/obs_mwuoyiyp_c773f6d6c016
tags: ["Hermes project registry", "SQLite inspection", "project folder mapping", "repo discovery policy", "commandrun"]
timestamp: 2026-11-24T12:49:11.809963+00:00
source: agentmemory
session_id: local-6553cd15b597e25d370561c35ed697087138345c4500b60b1cbc5906b34b6563
importance: 3
confidence: 1
---
# Summary

Inspected the Hermes projects database to enumerate registered projects, their primary and secondary folder paths, and metadata settings. The active project is hermes (p_4045d7fe), and repo discovery is currently disabled with no roots or exclusions configured.

## Facts
- Database file: ~/.hermes/projects.db with tables projects, project_folders, project_meta
- 14 projects returned: website (p_de24ddd0, /Volumes/www), openwarp (p_8da6b635), dxf (p_770c6748), crs-swag (p_23ec8d8b, archived=1), develop (p_aaea2288), hermes (p_4045d7fe, /Users/davec/.hermes), home (p_b4b1cb2e), imgtagplus (p_7431349e), eviction (p_d2874158, archived=1), multiboard (p_6afabd46), factor (p_8069fbcf), ctc (p_07edb157), designs (p_57da9a23), ideas (p_f427bbf4), equipment (p_4862a180); 15 rows total including archived
- No descriptions on most projects; only develop, home, ideas have non-empty description text
- Multi-folder projects: website has /Volumes/www (primary), /Volumes/www/html, /Volumes/design; dxf has /Volumes/Work/spotlights/DXF (primary) plus /Users/davec/Desktop/DXF; factor has /Users/davec/Factor primary plus FactorWork and FactorCode/re-factor; designs has iCloud 3CL/design primary plus /Volumes/design
- develop project bundles sub-folders VoidBreath, Factor, TiltPal, V, CameraGrid, Leveler
- project_meta rows: active_id = p_4045d7fe (hermes); repo_discovery_policy = {"enabled":false,"exclude_paths":[],"roots":[]}
- Duration 481ms, no error message

## Concepts
- Hermes project registry
- SQLite inspection
- project folder mapping
- repo discovery policy

## Files
- `~/.hermes/projects.db`

_Importance: 3 · Confidence: 1_
