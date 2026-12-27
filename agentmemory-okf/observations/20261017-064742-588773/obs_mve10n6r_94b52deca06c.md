---
type: FileRead
title: Read sanoid-syncoid-operations SKILL.md (lines 200-249): monitor restore, pruning, pitfalls
description: DevOps skill doc covering sanoid/syncoid monitor recovery and offsite snapshot pruning
resource: agentmemory://observation/obs_mve10n6r_94b52deca06c
tags: ["sanoid syncoid monitoring", "ZFS snapshot pruning", "xargs ARG_MAX pitfall", "Nagios exit codes", "fileread"]
timestamp: 2026-10-18T16:14:58.655887+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 5
confidence: 1
---
# Summary

Read lines 200-249 of the sanoid-syncoid-operations skill doc, covering recovery of the missing monitor script (restore from /etc/usr/local/bin/), interpretation of exit code 2 as expected CRITICAL findings, and emergency mass snapshot pruning on the offsite rsync.net target with anchor preservation and xargs/zfs destroy pitfalls.

## Facts
- Monitor script canonical source: /etc/usr/local/bin/sanoid-syncoid-monitor.sh (plus .bak-* backup); restore to /usr/local/bin/sanoid-syncoid-monitor.sh
- Recovery order: restore script, chmod 755, daemon-reload, start service, restart timer
- Monitor script aggregates --monitor-health, --monitor-capacity, --monitor-snapshots and returns worst-case Nagios exit code
- Exit code 2 from monitor service is expected when genuine CRITICAL issues reported; not a broken script
- dpool/docker and dpool/podman are replication targets receiving snapshots via syncoid, not local autosnap; "no daily snapshots at all!" is expected for them
- Mass pruning on offsite rsync.net: keep one anchor autosnap snapshot, destroy everything older; never destroy a snapshot syncoid still uses as a base
- Pitfall: xargs -n 100 overflows ARG_MAX with 1400+ snapshot names; always use -L 1
- Pitfall: zfs destroy with many comma-separated names can hit "too many arguments"; destroy in batches of ~8 or use xargs -L 1

## Concepts
- sanoid syncoid monitoring
- ZFS snapshot pruning
- xargs ARG_MAX pitfall
- Nagios exit codes

## Files
- `/Users/davec/.hermes/profiles/systems/skills/devops/sanoid-syncoid-operations/SKILL.md`

_Importance: 5 · Confidence: 1_
