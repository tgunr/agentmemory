---
type: CommandRun
title: Merge conflicts found in projects_db.py
description: Unresolved Git merge markers at lines 573-607
resource: agentmemory://observation/obs_mxiy3w1h_45885acec727
tags: ["Git merge conflict", "merge conflict markers", "Python", "commandrun"]
timestamp: 2026-12-11T12:11:46.805197+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

A terminal command searched hermes_cli/projects_db.py for merge conflict markers and extracted conflict blocks. The file has unresolved conflicts around a repository-root persistence method: HEAD retains an only_if_current_policy flag and DiscoveryPolicyChanged exception, while commit 8036ad102b removed both to scope discovered repos by active profile. The merge must be resolved before the code can function correctly.

## Facts
- File ~/.hermes/hermes-agent/hermes_cli/projects_db.py contains unresolved merge conflict markers
- Conflict markers detected at lines 573, 579, 591, and 607 via grep
- HEAD branch defines DiscoveryPolicyChanged exception class; branch 8036ad102b removes it
- HEAD method signature includes only_if_current_policy: bool = False parameter; other branch omits it
- Conflicting method persists scanned (root, label) repo roots for a profile and returns row count
- Commit 8036ad102b message: "fix(projects): scope discovered_repos by active profile"

## Concepts
- Git merge conflict
- merge conflict markers
- Python

## Files
- `~/.hermes/hermes-agent/hermes_cli/projects_db.py`

_Importance: 5 · Confidence: 1_
