---
type: CommandRun
title: Query Hermes projects.db for active project list
description: Terminal sqlite3 query listing root and all non-archived projects
resource: agentmemory://observation/obs_mxhno9kn_4781f1cf14a3
tags: ["SQLite query", "project registry", "project hierarchy", "parent-child projects", "Hermes projects database", "commandrun"]
timestamp: 2026-12-10T14:31:55.511779+00:00
source: agentmemory
session_id: local-7af50b71b6623d971cb714eb1cc57c54420ebebda86847b6a0015f7111565eeb
importance: 3
confidence: 1
---
# Summary

The agent ran a sqlite3 query against the Hermes projects registry to enumerate active root projects and the full project hierarchy including parent_id relationships. The output confirms a 20-project registry with 15 top-level and 4 nested projects (laser under designs, onefinity and p3 under equipment, xtool-studio under software). This mapping is useful for path resolution and understanding project organization.

## Facts
- Database path: ~/.hermes/projects.db
- Query 1 selected slug, name, primary_path for projects with parent_id IS NULL AND archived=0, ordered by name
- Query 2 selected id, slug, name, primary_path, parent_id for all archived=0 projects, ordered by name
- Command exit_code 0; duration 900ms
- 15 root projects: ctc, dxf, designs, develop, equipment, factor, hermes, home, ideas, multiboard, openwarp, software, systems, website, imgtagplus
- Root projects with IDs: p_07edb157 ctc (/Users/davec/Library/CloudStorage/Nextcloud-cloud.polymicro.net-Dave/CTC), p_770c6748 dxf (/Users/davec/Work/spotlights/DXF), p_57da9a23 designs (/Volumes/design), p_aaea2288 develop (/Users/davec/projects/Develop), p_4862a180 equipment (/Volumes/projects/Equipment), p_8069fbcf factor (/Users/davec/Factor), p_4045d7fe hermes (/Users/davec/.hermes), p_b4b1cb2e home (/Users/davec), p_f427bbf4 ideas (/Volumes/projects/Ideas), p_6afabd46 multiboard (/Volumes/projects/Multiboard), p_8da6b635 openwarp (/Users/davec/Work/openwarp), p_16507e75 software (/Volumes/projects/Software), p_70579250 systems (/Volumes/projects/Systems), p_de24ddd0 website (/Volumes/www), p_7431349e imgtagplus (/Users/davec/Desktop/DXF/imgtagplus)
- Child projects: laser (p_fe9fd425, parent p_57da9a23 designs, path /Volumes/projects/Designs/Laser); onefinity (p_bcb8ff18, parent p_4862a180 equipment, /Volumes/projects/Equipment/Onefinity); p3 (p_2ff8a9f6, parent p_4862a180 equipment, /Volumes/projects/Equipment/P3); xtool-studio (p_0d8ef9b0, parent p_16507e75 software, "/Volumes/projects/Software/Xtool Studio")
- Parent paths in DB differ from child paths for laser (designs root is /Volumes/design but child is /Volumes/projects/Designs/Laser)

## Concepts
- SQLite query
- project registry
- project hierarchy
- parent-child projects
- Hermes projects database

## Files
- `~/.hermes/projects.db`

_Importance: 3 · Confidence: 1_
