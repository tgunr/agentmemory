---
type: CommandRun
title: Update project metadata in SQLite
description: Modifying project hierarchy and description via terminal
resource: agentmemory://observation/obs_mx2fndig_804f5a6b0723
tags: ["SQLite", "database update", "project hierarchy", "commandrun"]
timestamp: 2026-11-29T22:50:44.392187+00:00
source: agentmemory
session_id: local-64c0daac97d0d43cdc85c5d92378344c2836bd30747ffbcad462c543e36111b9
importance: 5
confidence: 1
---
# Summary

The user executed a SQLite command to update the 'xtool-studio' project entry. This links the project to a new parent ID and updates its description in the local Hermes project database.

## Facts
- Database location: ~/.hermes/projects.db
- Target project slug: 'xtool-studio'
- New parent_id: 'p_16507e75'
- New description: 'Knowledge for Xtool Studio'
- Command exited with status 0 (success)

## Concepts
- SQLite
- database update
- project hierarchy

## Files
- `~/.hermes/projects.db`

_Importance: 5 · Confidence: 1_
