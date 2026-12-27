---
type: FileRead
title: Read projects_db.py lines 536-600
description: Inspected discovered repos and project lookup functions
resource: agentmemory://observation/obs_mxm3yc4n_ef566775e43d
tags: ["project database", "discovered repos", "path resolution", "branch naming", "fileread"]
timestamp: 2026-12-13T17:18:43.943407+00:00
source: agentmemory
session_id: local-af2d60a8feee2b8ff95c7d61a4629934bbbd696b590f356fc35642c6ecf42411
importance: 3
confidence: 1
---
# Summary

Read a slice of projects_db.py covering discovered repo upsert/listing, project_for_path ownership resolution, and branch_name_for generation. These functions handle profile-scoped repo caching, path-to-project resolution via longest-ancestor match, and deterministic git branch naming for project-linked kanban tasks.

## Facts
- File: hermes_cli/projects_db.py, lines 536-600
- Function upsert_discovered_repos: persists scanned (root, label) repo roots per profile, with replace mode deleting stale rows first
- only_if_current_policy raises DiscoveryPolicyChanged if cache reconciled to another policy during write transaction
- list_discovered_repos returns cached repo roots for profile ordered by last_seen DESC
- project_for_path resolves path to owning project by longest folder match, excluding archived by default
- branch_name_for generates deterministic <project-slug>/<task-id>[-<title-slug>] branch name

## Concepts
- project database
- discovered repos
- path resolution
- branch naming

## Files
- `hermes_cli/projects_db.py`

_Importance: 3 · Confidence: 1_
