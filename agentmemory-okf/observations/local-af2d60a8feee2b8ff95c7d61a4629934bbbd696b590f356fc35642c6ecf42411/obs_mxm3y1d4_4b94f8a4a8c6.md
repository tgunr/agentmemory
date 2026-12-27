---
type: CommandRun
title: Merge conflict in projects_db.py: policy gating vs profile scoping
description: git diff reveals unresolved conflict in record_discovered_repos
resource: agentmemory://observation/obs_mxm3y1d4_4b94f8a4a8c6
tags: ["merge conflict", "discovered_repos", "profile scoping", "discovery policy", "SQLite", "commandrun"]
timestamp: 2026-12-13T17:18:29.992886+00:00
source: agentmemory
session_id: local-af2d60a8feee2b8ff95c7d61a4629934bbbd696b590f356fc35642c6ecf42411
importance: 7
confidence: 1
---
# Summary

A git diff exposed an unresolved merge conflict in hermes_cli/projects_db.py. The two sides each introduced a different feature: HEAD adds discovery-policy change detection (DiscoveryPolicyChanged / only_if_current_policy), while the profile-scoping branch adds an _active_profile() helper and a profile column to discovered_repos. The resolution must reconcile both features in record_discovered_repos.

## Facts
- Unresolved merge conflict in hermes_cli/projects_db.py between HEAD and commit 9aae281915
- HEAD adds DiscoveryPolicyChanged class and only_if_current_policy parameter to record_discovered_repos
- Other branch (9aae281915) adds _active_profile() helper and profile parameter scoping discovered_repos rows
- Both branches modify discovered_repos inserts: profile column vs policy-key gating
- Conflict spans record_discovered_repos signature, docstring, and write transaction logic

## Concepts
- merge conflict
- discovered_repos
- profile scoping
- discovery policy
- SQLite

## Files
- `hermes_cli/projects_db.py`

_Importance: 7 · Confidence: 1_
