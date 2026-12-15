---
type: discovery
title: Initial Project Structure Exploration
description: Listing root directory and top-level subdirectories
resource: agentmemory://observation/obs_msaignit_85a6af80f95a
tags: ["project structure", "sqlite database", "cnc migration", "uv package manager", "discovery"]
timestamp: 2026-08-01T15:13:07.345463+00:00
source: agentmemory
session_id: 20260801_075936_c47c4c
importance: 3
confidence: 1
---
# Summary

Performed a broad directory listing to understand the application architecture and file organization. Identified core components including state management via SQLite, agent memories, and presence of recent migration backups.

## Facts
- The project root contains several key directories: bin, cache, desktop, hooks, lsp, logs, memories, plans, profiles, skills, state, and workspace.
- Database files are present: projects.db, state.db, and verification_evidence.db.
- Migration backups are visible, specifically projects.db.pre-cnc-migration.bak and state.db.pre-cnc-migration.bak.
- Configuration is managed via config.yaml and various json files (auth.json, channel_directory.json).
- The project uses uv/uvx in the bin directory.

## Concepts
- project structure
- sqlite database
- cnc migration
- uv package manager

## Files
- `config.yaml`
- `projects.db`
- `state.db`
- `SOUL.md`
- `MEMORY.md`

_Importance: 3 · Confidence: 1_
