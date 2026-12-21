---
type: CommandRun
title: Inspect Hermes projects database and Recipes directory
description: Terminal query of SQLite schema/data and ls of recipe files
resource: agentmemory://observation/obs_mthlanu8_57ee3871f580
tags: ["SQLite database schema", "Hermes profiles", "project metadata", "recipe files", "commandrun"]
timestamp: 2026-08-31T18:46:32.238703+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 4
confidence: 1
---
# Summary

A terminal command inspected the Hermes personal projects SQLite database, revealing its schema and two registered project folders (Recipes and USAA Finance) with USAA set as active. It also listed the Recipes directory contents, showing various recipe documents, bookmarks, and organizational subfolders.

## Facts
- Database at ~/.hermes/profiles/personal/projects.db contains projects table with columns id, slug, name, description, icon, color, board_slug, primary_path, created_at, archived
- Project folders: p_630fef30 at /Users/davec/Documents/Recipes and p_ee2a7d4a at /Users/davec/Documents/Finance/USAA, both archived=0
- Project meta shows active_id=p_ee2a7d4a and repo_discovery_policy={"enabled":true,"exclude_paths":[],"roots":[]}
- /Users/davec/Documents/Recipes/ contains AGENTS.md, recipe .rtf/.rtfd files, webloc, PDF, and subfolders images, meal-plans, notes, recipes, shopping-lists

## Concepts
- SQLite database schema
- Hermes profiles
- project metadata
- recipe files

## Files
- `~/.hermes/profiles/personal/projects.db`
- `/Users/davec/Documents/Recipes/`

_Importance: 4 · Confidence: 1_
