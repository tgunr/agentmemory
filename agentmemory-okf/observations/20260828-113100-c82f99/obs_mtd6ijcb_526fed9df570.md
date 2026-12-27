---
type: FileRead
title: Read project scaffolding functions in projects.py
description: Lines 109-163 of /Users/davec/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py
resource: agentmemory://observation/obs_mtd6ijcb_526fed9df570
tags: ["project scaffolding", "workspace initialization", "filesystem operations", "slug generation", "directory relocation", "fileread"]
timestamp: 2026-08-28T16:41:40.711118+00:00
source: agentmemory
session_id: 20260828_113100_c82f99
importance: 5
confidence: 1
---
# Summary

Read lines 109-163 of projects.py, revealing three helper functions: _scaffold_workspace for initializing project directory structure with AGENTS.md and brief.md, _slug for generating filesystem-safe project name slugs, and the beginning of _relocate_disk for moving project folders. The file is 591 lines total and the read was truncated, so more content remains to be read.

## Facts
- File contains 591 lines total, 25044 bytes; read was truncated at line 163
- _scaffold_workspace(path, name, description) creates project directory, AGENTS.md, notes/brief.md, and subdirectories (notes, design, toolpaths, output)
- _scaffold_workspace is a no-op if directory already exists and never overwrites user files
- _slug(name) converts a project name to a filesystem-safe lowercase hyphenated slug, defaulting to "project" if empty
- _relocate_disk(old_path, new_path) moves a project folder from old to new path and returns a status note
- Next read should use offset=164 to continue from line 164

## Concepts
- project scaffolding
- workspace initialization
- filesystem operations
- slug generation
- directory relocation

## Files
- `/Users/davec/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py`

_Importance: 5 · Confidence: 1_
