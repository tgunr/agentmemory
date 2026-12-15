---
type: CommandRun
title: Query project metadata from SQLite
description: Investigating child projects under the Designs parent directory
resource: agentmemory://observation/obs_mwz8ur8y_1c72d39f065c
tags: ["SQLite", "project metadata", "filesystem hierarchy", "commandrun"]
timestamp: 2026-11-27T17:17:12.946052+00:00
source: agentmemory
session_id: local-76aef2755ee900d45601e498e6a8f99baa2a7c7604bc7456ecb80e31e919b6fc
importance: 3
confidence: 0.9
---
# Summary

The system executed a SQL query via terminal to list sub-projects under a specific design parent. This identified the 'Laser' project and its absolute filesystem path.

## Facts
- Query targeted projects with parent_id 'p_57da9a23' in ~/.hermes/projects.db
- Found one child project: ID 'p_fe9fd425', slug 'laser', name 'Laser', path '/Volumes/projects/Designs/Laser'

## Concepts
- SQLite
- project metadata
- filesystem hierarchy

## Files
- `~/.hermes/projects.db`
- `/Volumes/projects/Designs/Laser`

_Importance: 3 · Confidence: 0.9_
