---
type: file_edit
title: Update projects skill documentation
description: Clarify sidebar database scoping for Hermes profiles
resource: agentmemory://observation/obs_ms86v6qt_ae23d86f1750
tags: ["per-profile database", "Hermes profile scoping", "database isolation", "file_edit"]
timestamp: 2026-07-31T00:12:57.697325+00:00
source: agentmemory
session_id: a9f0b22bda1a
importance: 7
confidence: 1
---
# Summary

The documentation for the 'projects' skill was updated to prevent database misconfiguration. It explicitly warns that projects must be stored in the profile-specific database rather than the global one to ensure visibility in the Desktop sidebar.

## Facts
- Sidebar DB is per-profile, not global.
- The Desktop sidebar reads `$HERMES_HOME/projects.db` where `$HERMES_HOME` is `~/.hermes/profiles/<name>`.
- Writing to the bare global `~/.hermes/projects.db` creates orphan rows that won't appear in named profile sidebars.
- Target path for project registration/cleaning: `~/.hermes/profiles/${HERMES_PROFILE}/projects.db`

## Concepts
- per-profile database
- Hermes profile scoping
- database isolation

## Files
- `SKILL.md`

_Importance: 7 · Confidence: 1_
