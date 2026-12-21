---
type: CommandRun
title: Project metadata and folder registry from SQLite
description: Inspected /Users/davec/.hermes/projects.db project_meta and project_folders tables
resource: agentmemory://observation/obs_mvxqdy9s_0cfcad8e7319
tags: ["SQLite project registry", "Hermes project metadata", "repo discovery policy", "multi-root project mapping", "project folders", "commandrun"]
timestamp: 2026-11-01T11:12:47.292206+00:00
source: agentmemory
session_id: local-7639efe6cf94028cbc97e241be74d377d9f95e5c68453db289d271cb12ca471a
importance: 2
confidence: 1
---
# Summary

A terminal query inspected SQLite project metadata and folder mappings in /Users/davec/.hermes/projects.db. It showed the active project is p_b4b1cb2e rooted at /Users/davec, repo discovery is disabled, and many project IDs map to one or more paths, including multi-root and subproject entries. The result was truncated after p_de24ddd0, so remaining folder rows are unknown.

## Facts
- project_meta contains active_id p_b4b1cb2e and repo_discovery_policy {"enabled":false,"exclude_paths":[],"roots":[]}.
- project_folders has columns project_id, path, label, is_primary, and added_at; one project_id can have multiple folder rows, with is_primary marking the primary folder.
- Visible mappings include p_07edb157 -> /Users/davec/Library/CloudStorage/Nextcloud-cloud.polymicro.net-davec/CTC; p_23ec8d8b -> /Volumes/www/html/crs; p_4045d7fe -> /Users/davec/.hermes; p_4933fee3 -> /Users/davec/Documents/Recipes; p_5f5b5733 -> /Users/davec/MCP_Local/turboquant-mlx-work; p_6afabd46 -> /Volumes/projects/Multiboard; p_7431349e -> /Users/davec/Desktop/DXF/imgtagplus.
- p_770c6748 maps to /Users/davec/Desktop/DXF with is_primary 0 and /Users/davec/Work/spotlights/DXF with is_primary 1.
- p_8069fbcf maps to /Users/davec/Factor with is_primary 1, /Volumes/alpha/sources/FactorCode/re-factor with is_primary 0, and /Volumes/alpha/sources/FactorWork with is_primary 0.
- p_8da6b635 maps to /Users/davec/Work/openwarp.
- p_aaea2288 maps to /Users/davec/projects/Develop with is_primary 1 plus subproject folders /Users/davec/projects/Develop/CameraGrid, /Users/davec/projects/Develop/Factor, /Users/davec/projects/Develop/Leveler, /Users/davec/projects/Develop/TiltPal, /Users/davec/projects/Develop/V, and /Users/davec/projects/Develop/VoidBreath, all with is_primary 0 and labels CameraGrid, Factor, Leveler, TiltPal, V, and VoidBreath respectively.
- p_b3299a31 maps to /Users/davec/Desktop/BoxTap.
- p_b4b1cb2e maps to /Users/davec with is_primary 1 and is the active project.
- p_c7914135 maps to /Users/davec/Documents/Finance/USAA; p_d2874158 maps to /Users/davec/Documents/Eviction; p_da6a8747 maps to /Volumes/projects/3D.
- p_de24ddd0 maps to /Volumes/design with is_primary 0, /Volumes/www with is_primary 1, and /Volumes/www/html with is_primary 0; the output was truncated after this row.

## Concepts
- SQLite project registry
- Hermes project metadata
- repo discovery policy
- multi-root project mapping
- project folders

## Files
- `/Users/davec/.hermes/projects.db`

_Importance: 2 · Confidence: 1_
