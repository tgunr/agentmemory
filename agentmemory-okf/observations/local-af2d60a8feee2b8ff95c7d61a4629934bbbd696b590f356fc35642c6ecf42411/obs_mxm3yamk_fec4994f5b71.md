---
type: file_edit
title: Resolved merge conflict in hermes_cli/projects_db.py combining profile scoping with policy-change guard
description: Merged both sides of a conflict in the discovered-repos persistence function
resource: agentmemory://observation/obs_mxm3yamk_fec4994f5b71
tags: ["merge conflict resolution", "profile scoping", "discovery cache", "Python", "file_edit"]
timestamp: 2026-12-13T17:18:41.996352+00:00
source: agentmemory
session_id: local-af2d60a8feee2b8ff95c7d61a4629934bbbd696b590f356fc35642c6ecf42411
importance: 7
confidence: 1
---
# Summary

A Python script resolved a git merge conflict in hermes_cli/projects_db.py by combining the HEAD and 9aae281915 branches. It retained both the DiscoveryPolicyChanged exception and the profile-scoping machinery, merging their respective parameters and docstrings into a single coherent function. The resulting file has no leftover conflict markers.

## Facts
- File edited: hermes_cli/projects_db.py
- Kept DiscoveryPolicyChanged(RuntimeError) exception class from HEAD side
- Kept _active_profile() helper (returns active profile name or "default") from 9aae281915 side
- Merged function signature to accept both only_if_current_policy and profile parameters
- Added defaulting logic: if profile is None, profile = _active_profile()
- Merged docstrings to document both profile scoping and policy-change guard behavior
- No conflict markers remain in the file (verified by script output)

## Concepts
- merge conflict resolution
- profile scoping
- discovery cache
- Python

## Files
- `hermes_cli/projects_db.py`

_Importance: 7 · Confidence: 1_
