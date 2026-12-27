---
type: CommandRun
title: Inspect Hermes project metadata in default and develop profiles
description: SQLite query of ~/.hermes/projects.db and ~/.hermes/profiles/develop/projects.db comparing repo discovery settings
resource: agentmemory://observation/obs_mxyhfs42_c6d6729b6dba
tags: ["Hermes project metadata", "repo discovery policy", "SQLite project_folders", "development profile configuration", "commandrun"]
timestamp: 2026-12-22T09:09:26.930641+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 3
confidence: 1
---
# Summary

A terminal command queried SQLite databases storing Hermes project metadata to compare configuration across profiles. It revealed that repository discovery is disabled by default but enabled in the develop profile, which also registers the freefall project as primary. This helps confirm which profile settings and registered paths are active.

## Facts
- Default profile ~/.hermes/projects.db project_meta shows repo_discovery_policy enabled=false with empty exclude_paths and roots; active_id=p_b4b1cb2e.
- develop profile ~/.hermes/profiles/develop/projects.db project_meta shows repo_discovery_policy enabled=true.
- develop profile project_folders contains project p_6ba23579 at path /Users/davec/Work/freefall with is_primary=1, added_at=1797780104, and an empty label.

## Concepts
- Hermes project metadata
- repo discovery policy
- SQLite project_folders
- development profile configuration

## Files
- `~/.hermes/projects.db`
- `~/.hermes/profiles/develop/projects.db`

_Importance: 3 · Confidence: 1_
