---
type: FileRead
title: Read sanoid-syncoid-operations SKILL.md (offset 100)
description: Operational runbook for ZFS sanoid/syncoid replication issues
resource: agentmemory://observation/obs_mve110iw_a61e3b3adbcf
tags: ["sanoid", "syncoid", "ZFS replication", "syncoid-runner", "D-state process", "zfs receive resume token", "fileread"]
timestamp: 2026-10-18T16:15:15.941244+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 5
confidence: 1
---
# Summary

Continued reading the sanoid/syncoid operations skill runbook covering high-volume podman dataset exclusion, expected monitor CRITICAL flags on replication targets, dead destination and stale source block cleanup, unkillable D-state zfs receive recovery, and a critical early-return bug in syncoid-runner that silently disables replication under --cleanup.

## Facts
- File path: /Users/davec/.hermes/profiles/systems/skills/devops/sanoid-syncoid-operations/SKILL.md
- Read offset 100, limit 60 lines (lines 100-159)
- dpool/podman replication target has 383 short-lived datasets causing ~4.5k errors/day; fix is option_exclude-datasets = "dpool/podman/*" then regenerate /etc/cron.d/syncoid-jobs
- Replication targets dpool/docker and dpool/podman legitimately report "no daily snapshots" in sanoid monitor; do not add local autosnaps
- Dead destination_2 (rsyncz.polymicro.net) and stale source blocks (alpha/windows, alpha/root, alpha/save, beta/3cl) should be removed from conf then cron regenerated
- zfs receive can enter unkillable D-state on target; requires waiting or reboot, then rollback to last common syncoid snap
- syncoid-runner --cleanup has early return bug in /usr/local/bin/syncoid-runner: prunes then exits without syncing; remove early return, py_compile, restart cron
- syncoid-runner.service can fail with Result: signal (TERM) after long runs (truncated)

## Concepts
- sanoid
- syncoid
- ZFS replication
- syncoid-runner
- D-state process
- zfs receive resume token

## Files
- `/Users/davec/.hermes/profiles/systems/skills/devops/sanoid-syncoid-operations/SKILL.md`

_Importance: 5 · Confidence: 1_
