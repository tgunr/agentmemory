---
type: discovery
title: Database Schema and Project Metadata Inspection
description: Querying SQLite projects database and plugin directory
resource: agentmemory://observation/obs_muwfvpf9_a5fb64e4f573
tags: ["SQLite database schema", "Project metadata", "Filesystem mapping", "discovery"]
timestamp: 2026-10-06T08:51:11.347521+00:00
source: agentmemory
session_id: 20261006_033134_c51687
importance: 5
confidence: 1
---
# Summary

Executed a Python script to explore the Hermes project database and filesystem structure. Discovered the relationship between project slugs, metadata, and their corresponding filesystem paths, providing a map of the user's development environment.

## Facts
- Database location: /Users/davec/.hermes/projects.db
- Tables identified: projects, project_folders, project_meta
- Active project ID: p_7431349e (imgtagplus)
- Plugin directory: /Users/davec/.hermes/desktop-plugins contains 'kilo-usage'
- Projects are mapped to local paths and volume paths (e.g., /Volumes/www, /Users/davec/projects)

## Concepts
- SQLite database schema
- Project metadata
- Filesystem mapping

## Files
- `/Users/davec/.hermes/projects.db`
- `/Users/davec/.hermes/desktop-plugins`

_Importance: 5 · Confidence: 1_
