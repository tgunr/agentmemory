---
type: file_edit
title: Update project database path logic
description: Patching the 'projects' skill to support profile-based database locations
resource: agentmemory://observation/obs_ms86urrl_e9c6ae461a68
tags: ["environment variables", "SQLite", "multi-tenancy", "shell scripting", "profile management", "file_edit"]
timestamp: 2026-07-31T00:12:38.286067+00:00
source: agentmemory
session_id: a9f0b22bda1a
importance: 6
confidence: 1
---
# Summary

The 'projects' skill was updated to allow multi-profile support by relocating the SQLite database into a profile-specific directory. This enables users to maintain separate project databases using the HERMES_PROFILE environment variable.

## Facts
- Replaced hardcoded ~/.hermes/projects.db with a dynamic path using the HERMES_PROFILE environment variable
- New path format: ~/.hermes/profiles/${HERMES_PROFILE:-default}/projects.db
- Introduced PROJDB variable to the shell script snippet to maintain DRY principles

## Concepts
- environment variables
- SQLite
- multi-tenancy
- shell scripting
- profile management

## Files
- `SKILL.md`

_Importance: 6 · Confidence: 1_
