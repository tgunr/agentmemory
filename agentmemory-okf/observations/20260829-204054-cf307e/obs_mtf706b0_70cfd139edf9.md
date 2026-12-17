---
type: CommandRun
title: Explore Hermes project databases and storage
description: Querying sqlite3 databases and local storage for project paths
resource: agentmemory://observation/obs_mtf706b0_70cfd139edf9
tags: ["sqlite3 database inspection", "LevelDB local storage", "project path mapping", "commandrun"]
timestamp: 2026-08-30T02:30:55.976467+00:00
source: agentmemory
session_id: 20260829_204054_cf307e
importance: 4
confidence: 1
---
# Summary

The user executed a series of diagnostic commands to identify project mappings and paths within the Hermes application's database and local storage. This helps determine how the system tracks project locations on the filesystem.

## Facts
- Main projects.db contains projects: OpenWarp (/Users/davec/Work/openwarp), designs (/Users/davec/Work/designs), and TurboQuant (/Users/davec/MCP_Local/turboquant-mlx-work).
- Searched /Users/davec/.hermes/projects.db and profiles/default/projects.db.
- Attempted to scrape LevelDB local storage for paths related to /Volumes/davec.

## Concepts
- sqlite3 database inspection
- LevelDB local storage
- project path mapping

## Files
- `/Users/davec/.hermes/projects.db`
- `/Users/davec/.hermes/profiles/default/projects.db`

_Importance: 4 · Confidence: 1_
