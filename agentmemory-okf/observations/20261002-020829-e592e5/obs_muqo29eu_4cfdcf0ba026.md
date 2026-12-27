---
type: CommandRun
title: Verified cc profile projects.db for shop/personal slugs
description: Query against profiles/cc/projects.db returned existing shop rows
resource: agentmemory://observation/obs_muqo29eu_4cfdcf0ba026
tags: ["SQLite project registry", "profile database verification", "commandrun"]
timestamp: 2026-10-02T07:53:37.060041+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 4
confidence: 1
---
# Summary

Ran a verification query against the cc profile's projects database looking for shop/personal slugs and their folder mappings. Two shop projects were found with primary folders under /Volumes/projects/3D, confirming the expected rows exist.

## Facts
- Database queried: profiles/cc/projects.db
- Projects matching shop%: shop_3d-prints, shop_3d-prints-sharpwheel
- project_folders: p_49e576ff -> /Volumes/projects/3D (is_primary=1)
- project_folders: p_927cd57e -> /Volumes/projects/3D/SharpWheel (is_primary=1)
- Exit code 0, no error

## Concepts
- SQLite project registry
- profile database verification

## Files
- `profiles/cc/projects.db`

_Importance: 4 · Confidence: 1_
