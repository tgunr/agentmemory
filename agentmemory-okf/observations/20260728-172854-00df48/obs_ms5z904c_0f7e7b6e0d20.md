---
type: CommandRun
title: Search for Hermes home directory references
description: Investigating projects_db.py for path resolution logic
resource: agentmemory://observation/obs_ms5z904c_0f7e7b6e0d20
tags: ["profile-aware path resolution", "environment variables", "hermes_constants", "commandrun"]
timestamp: 2026-07-29T11:04:12.990400+00:00
source: agentmemory
session_id: 20260728_172854_00df48
importance: 4
confidence: 1
---
# Summary

The user searched for references to HERMES_HOME within the projects_db.py file. This confirms that the project database path is determined dynamically via get_hermes_home() to support profile-specific configurations.

## Facts
- projects_db.py uses get_hermes_home() to resolve the $HERMES_HOME path.
- The projects database is stored at $HERMES_HOME/projects.db.
- The path resolution is profile-aware.
- get_hermes_home is imported from hermes_constants.

## Concepts
- profile-aware path resolution
- environment variables
- hermes_constants

## Files
- `~/.hermes/hermes-agent/hermes_cli/projects_db.py`

_Importance: 4 · Confidence: 1_
