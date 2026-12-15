---
type: CommandRun
title: Query project database for Hermes projects
description: Inspecting SQLite database for project metadata and folder structures
resource: agentmemory://observation/obs_mxhqsua3_80f8fbb46c38
tags: ["SQLite", "project management", "database schema", "commandrun"]
timestamp: 2026-12-10T15:59:27.819908+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 4
confidence: 1
---
# Summary

The agent queried the local Hermes SQLite database to identify project IDs and paths for 'hermes' and related slugs. It discovered that 'hermes' exists with ID p_4045d7fe but found no specific records for 'hermesagent' in the initial filter.

## Facts
- The project 'hermes' has ID 'p_4045d7fe'
- The primary path for 'hermes' is '/Users/davec/.hermes'
- Queries for 'hermesagent' or 'hermes-agent' returned no direct matches
- Database location: ~/.hermes/projects.db

## Concepts
- SQLite
- project management
- database schema

## Files
- `~/.hermes/projects.db`

_Importance: 4 · Confidence: 1_
