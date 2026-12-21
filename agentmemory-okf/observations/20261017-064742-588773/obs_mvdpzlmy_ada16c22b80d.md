---
type: file_edit
title: Add --cleanup sync fix section to SKILL.md
description: Patch to sanoid-syncoid-operations/SKILL.md
resource: agentmemory://observation/obs_mvdpzlmy_ada16c22b80d
tags: ["syncoid-runner cleanup sync bug", "cron replication", "SKILL.md documentation", "file_edit"]
timestamp: 2026-10-18T11:06:14.216111+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 5
confidence: 1
---
# Summary

A patch inserted a new troubleshooting section into SKILL.md explaining that syncoid-runner cron jobs passing --cleanup exit after pruning without executing syncoid sends, causing replication to appear healthy while no data is shipped. The documented fix removes the early return so prune and sync run together, with compile and service verification steps.

## Facts
- Patched /Users/davec/.hermes/profiles/systems/skills/devops/sanoid-syncoid-operations/SKILL.md
- Added section "syncoid-runner --cleanup cron entries never sync (the silent replication killer)"
- Issue: Python wrapper at /usr/local/bin/syncoid-runner runs prune block then returns early before the sync loop
- Result: cron prunes snapshots and exits without running any syncoid send, causing silent replication staleness
- Fix: remove early return so --cleanup falls through into the sync loop (one cron entry does prune + sync)
- Verification: python3 -m py_compile, systemctl restart cron, confirm syncoid-runner.service reaches "success"

## Concepts
- syncoid-runner cleanup sync bug
- cron replication
- SKILL.md documentation

## Files
- `/Users/davec/.hermes/profiles/systems/skills/devops/sanoid-syncoid-operations/SKILL.md`

_Importance: 5 · Confidence: 1_
