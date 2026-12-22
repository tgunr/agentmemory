---
type: CommandRun
title: SQLite schema inspection of Hermes projects database
description: Python script queried /Users/davec/.hermes/projects.db tables and a specific project row
resource: agentmemory://observation/obs_muwfgerb_0d95a23b8816
tags: ["SQLite database", "schema inspection", "project database", "commandrun"]
timestamp: 2026-10-06T08:39:17.683748+00:00
source: agentmemory
session_id: 20261006_033134_c51687
importance: 5
confidence: 1
---
# Summary

A Python script connected to the Hermes projects SQLite database, listed all table schemas from sqlite_master, then queried the projects table for an ID matching 'p_7431%'. The query returned one row revealing project p_7431349e (imgtagplsu) with its filesystem path and metadata, useful for understanding the project data model and locating project storage.

## Facts
- Database path: /Users/davec/.hermes/projects.db
- Tables found: projects, project_folders, project_meta, discovered_repos
- projects table columns: id, slug, name, description, icon, color, board_slug, primary_path, created_at, archived
- project_folders references projects(id) with ON DELETE CASCADE
- Row for id LIKE 'p_7431%': p_7431349e, slug/name 'imgtagplsu', primary_path '/Users/davec/Desktop/DXF/imgtagplus', created_at 1791275833, archived 0

## Concepts
- SQLite database
- schema inspection
- project database

## Files
- `/Users/davec/.hermes/projects.db`

_Importance: 5 · Confidence: 1_
