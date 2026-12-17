---
type: FileRead
title: Read project sidebar grouping reference
description: Context for hermes-desktop project architecture
resource: agentmemory://observation/obs_mvxqgkap_7959f61cb55c
tags: ["sidebar grouping", "RPC methods", "stale backend process", "project tree lookup", "UI preferences persistence", "fileread"]
timestamp: 2026-11-01T11:14:49.148662+00:00
source: agentmemory
session_id: local-7639efe6cf94028cbc97e241be74d377d9f95e5c68453db289d271cb12ca471a
importance: 5
confidence: 1
---
# Summary

The user read a reference document detailing how projects are surfaced and grouped in the Hermes Desktop application. This document provides troubleshooting steps for missing projects, raw ID rendering issues, and stale backend processes.

## Facts
- Sidebar grouping order is defined by SIDEBAR_GROUPING_ORDER in store/layout.ts: ['date','project','status','profile'].
- Project data is stored in <HERMES_HOME>/projects.db (per profile).
- Project RPC methods are provided via tui_gateway/methods_projects.py (projects.tree, projects.list, projects.project_sessions).
- UI preferences like sidebar grouping are stored in ~/.hermes/ui-preferences.json.
- Raw IDs in group headers indicate a mismatch between the session project owner mapping and the loaded $projectTree.
- A 503 error in desktop.log can indicate a stale backend running old code SHA.

## Concepts
- sidebar grouping
- RPC methods
- stale backend process
- project tree lookup
- UI preferences persistence

## Files
- `references/projects-sidebar-grouping.md`

_Importance: 5 · Confidence: 1_
