---
type: FileRead
title: Locate find_project and related helper functions in projects.py
description: Search returned find_project plus children_of, all_descendants definitions
resource: agentmemory://observation/obs_mtd9kxc9_fe8475bb85b8
tags: ["project registry", "YAML data model", "case-insensitive lookup", "hierarchy traversal", "fileread"]
timestamp: 2026-08-28T18:07:31.015562+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 3
confidence: 1
---
# Summary

A search for find_project in projects.py surfaced the function and its neighbors, showing the registry data model and project hierarchy helpers. These functions support case-insensitive project lookup and traversal of parent/child relationships.

## Facts
- File: /Users/davec/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py
- find_project(data, name) does case-insensitive lookup by name in data["projects"]
- children_of(data, name) returns projects whose parent matches name (case-insensitive)
- all_descendants(data, name) computes transitive children of name
- load/save registry helpers load_registry and save_registry read/write YAML registry

## Concepts
- project registry
- YAML data model
- case-insensitive lookup
- hierarchy traversal

## Files
- `/Users/davec/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py`

_Importance: 3 · Confidence: 1_
