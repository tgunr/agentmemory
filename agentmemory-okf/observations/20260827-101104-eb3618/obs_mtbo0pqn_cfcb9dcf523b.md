---
type: discovery
title: Inspect SQLite projects database schema and content
description: Querying /Users/davec/.hermes/projects.db for project metadata
resource: agentmemory://observation/obs_mtbo0pqn_cfcb9dcf523b
tags: ["SQLite", "Relational Database Schema", "Project Metadata Management", "discovery"]
timestamp: 2026-08-27T15:16:09.931353+00:00
source: agentmemory
session_id: 20260827_101104_eb3618
importance: 5
confidence: 0.9
---
# Summary

The agent queried the Hermes projects database to understand the internal storage structure. It successfully identified the relevant tables and column schema needed to interact with project data.

## Facts
- Database contains tables: discovered_repos, project_folders, project_meta, projects
- The projects table contains columns: id, slug, name, active, primary_path

## Concepts
- SQLite
- Relational Database Schema
- Project Metadata Management

## Files
- `/Users/davec/.hermes/projects.db`

_Importance: 5 · Confidence: 0.9_
