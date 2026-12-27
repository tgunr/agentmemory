---
type: CommandRun
title: Inspect merge conflicts in projects_db.py
description: Two conflict regions between HEAD and profile-scoping branch
resource: agentmemory://observation/obs_mxix4tqo_380bea80e0d5
tags: ["merge conflict", "discovered_repos", "profile scoping", "SQLite transaction", "commandrun"]
timestamp: 2026-12-11T11:44:30.864712+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 6
confidence: 1
---
# Summary

The inspected file has overlapping changes around discovered repository persistence. One side adds policy-change handling, while the other adds profile scoping to discovered_repos. Resolution must reconcile both behaviors without losing either feature.

## Facts
- hermes_cli/projects_db.py contains two unresolved merge conflict blocks.
- First conflict: HEAD defines DiscoveryPolicyChanged(RuntimeError), while branch 8036ad102b defines _active_profile() returning the active profile or "default".
- Second conflict: record_discovered_repos signature differs; HEAD includes only_if_current_policy, while branch includes profile.
- Branch version writes discovered repo rows with a profile value and deletes stale rows for that profile during replace.
- HEAD version checks get_discovery_policy_key(conn) and raises DiscoveryPolicyChanged when only_if_current_policy is set.

## Concepts
- merge conflict
- discovered_repos
- profile scoping
- SQLite transaction

## Files
- `hermes_cli/projects_db.py`

_Importance: 6 · Confidence: 1_
