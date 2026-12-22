---
type: FileRead
title: Read project registry functions from projects.py
description: /Users/davec/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py
resource: agentmemory://observation/obs_mtd86cyh_ac1eea1f425d
tags: ["YAML project registry", "hierarchical project traversal", "workspace scaffolding", "AGENTS.md template", "projects.py", "fileread"]
timestamp: 2026-08-28T17:28:11.798754+00:00
source: agentmemory
session_id: 20260828_122050_a979c1
importance: 5
confidence: 1
---
# Summary

Read lines 58-154 of projects.py, revealing the core project registry layer: path resolution, YAML load/save, case-insensitive project lookup, hierarchical descendant traversal, workspace scaffolding with standard subdirectories and markdown templates, and slug generation. This file manages project metadata and workspace initialization for the Hermes productivity system.

## Facts
- Lines 58-66 define registry_path(), resolving the projects.yaml location via HERMES_PROJECT_FILE, HERMES_HOME, and HERMES_PROFILE env vars.
- Lines 69-76 define load_registry(), loading YAML with defaults for projects and project_order lists.
- Lines 79-82 define save_registry(), creating parent directories and dumping YAML with sort_keys=False.
- Lines 85-90 define find_project(), performing case-insensitive lookup by project name.
- Lines 93-106 define children_of() and all_descendants() for hierarchical parent/child project traversal.
- Lines 109-145 define _scaffold_workspace(), creating notes/design/toolpaths/output subdirs plus AGENTS.md and notes/brief.md templates, no-op if directory exists.
- Lines 148-151 define _slug(), converting names to lowercase hyphenated filesystem-safe slugs.

## Concepts
- YAML project registry
- hierarchical project traversal
- workspace scaffolding
- AGENTS.md template
- projects.py

## Files
- `/Users/davec/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py`

_Importance: 5 · Confidence: 1_
