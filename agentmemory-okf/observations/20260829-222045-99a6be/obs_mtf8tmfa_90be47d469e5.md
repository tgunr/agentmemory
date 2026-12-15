---
type: discovery
title: Skill Discovery: projects
description: Details of the project registry management skill
resource: agentmemory://observation/obs_mtf8tmfa_90be47d469e5
tags: ["project registry", "SQLite workspace tracking", "per-profile configuration", "YAML metadata", "discovery"]
timestamp: 2026-08-30T03:21:49.507041+00:00
source: agentmemory
session_id: 20260829_222045_99a6be
importance: 6
confidence: 1
---
# Summary

The 'projects' skill provides a mechanism for organizing work into named projects across different Hermes profiles. It synchronizes SQLite data for the UI sidebar with YAML files for session and workspace tracking.

## Facts
- Manages two distinct registries: SQLite-backed `projects.db` for the sidebar and per-profile `projects.yaml` for workspace tracking.
- SQLite schema uses `projects` and `project_folders` tables (supporting multi-folder projects).
- YAML registry path is profile-dependent: `~/.hermes/profiles/<name>/projects.yaml` or `~/.hermes/projects.yaml` for default.
- Primary interface is a Python script: `~/.hermes/skills/productivity/projects/scripts/projects.py`.
- Supports commands: list, show, create, update, delete, archive, and session linking.

## Concepts
- project registry
- SQLite workspace tracking
- per-profile configuration
- YAML metadata

## Files
- `~/.hermes/profiles/<name>/projects.db`
- `~/.hermes/profiles/<name>/projects.yaml`
- `~/.hermes/skills/productivity/projects/scripts/projects.py`

_Importance: 6 · Confidence: 1_
