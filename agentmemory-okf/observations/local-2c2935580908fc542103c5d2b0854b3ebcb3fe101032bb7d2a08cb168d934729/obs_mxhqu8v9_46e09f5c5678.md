---
type: CommandRun
title: Update project metadata in SQLite
description: Modifying hermesagent project details in local database
resource: agentmemory://observation/obs_mxhqu8v9_46e09f5c5678
tags: ["SQLite", "project metadata", "relational database update", "commandrun"]
timestamp: 2026-12-10T16:00:33.381928+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

The command updated the 'projects' table to set a new parent relationship and description for the hermesagent project. A subsequent SELECT verified the changes and retrieved associated folder information.

## Facts
- Updated project 'hermesagent' with parent_id 'p_4045d7fe' and description 'Hermes agent'
- Project ID is p_75b42ba8
- Primary path is /Users/davec/.hermes/hermes-agent
- Database location: ~/.hermes/projects.db

## Concepts
- SQLite
- project metadata
- relational database update

## Files
- `~/.hermes/projects.db`

_Importance: 5 · Confidence: 1_
