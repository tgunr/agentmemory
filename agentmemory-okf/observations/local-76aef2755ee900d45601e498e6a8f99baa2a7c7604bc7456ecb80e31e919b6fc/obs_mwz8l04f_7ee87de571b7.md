---
type: CommandRun
title: List top-level projects in Hermes projects.db
description: Query of ~/.hermes/projects.db for non-archived root projects with their primary paths
resource: agentmemory://observation/obs_mwz8l04f_7ee87de571b7
tags: ["SQLite query", "project registry", "terminal", "file paths", "commandrun"]
timestamp: 2026-11-27T17:09:37.887519+00:00
source: agentmemory
session_id: local-76aef2755ee900d45601e498e6a8f99baa2a7c7604bc7456ecb80e31e919b6fc
importance: 2
confidence: 1
---
# Summary

A SQLite query against ~/.hermes/projects.db was run to retrieve root-level, non-archived projects and their primary filesystem paths. The result contains 13 projects spanning local, Nextcloud, iCloud, and external volumes, providing a slug-to-path mapping for resolving project references.

## Facts
- Command: sqlite3 ~/.hermes/projects.db "SELECT id, slug, name, primary_path FROM projects WHERE parent_id IS NULL AND archived=0 ORDER BY name"
- Query returned 13 top-level non-archived projects ordered by name, exit code 0
- ctc (p_07edb157) maps to /Users/davec/Library/CloudStorage/Nextcloud-cloud.polymicro.net-Dave/CTC
- dxf (p_770c6748) maps to /Users/davec/Work/spotlights/DXF
- designs (p_57da9a23) maps to /Users/davec/Library/Mobile Documents/com~apple~CloudDocs/3CL/design
- develop (p_aaea2288) maps to /Users/davec/projects/Develop
- equipment (p_4862a180) maps to /Volumes/projects/Equipment
- factor (p_8069fbcf) maps to /Users/davec/Factor
- hermes (p_4045d7fe) maps to /Users/davec/.hermes
- home (p_b4b1cb2e) maps to /Users/davec
- ideas (p_f427bbf4) maps to /Volumes/projects/Ideas
- multiboard (p_6afabd46) maps to /Volumes/projects/Multiboard
- openwarp (p_8da6b635) maps to /Users/davec/Work/openwarp
- website (p_de24ddd0) maps to /Volumes/www
- imgtagplus (p_7431349e) maps to /Users/davec/Desktop/DXF/imgtagplus

## Concepts
- SQLite query
- project registry
- terminal
- file paths

## Files
- `~/.hermes/projects.db`

_Importance: 2 · Confidence: 1_
