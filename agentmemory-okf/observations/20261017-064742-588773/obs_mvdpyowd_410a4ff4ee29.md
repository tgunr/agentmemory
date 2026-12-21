---
type: Observation
title: Viewed Sanoid/Syncoid monitoring template script
description: skill_view retrieved templates/sanoid-syncoid-monitor.sh for the sanoid-syncoid-operations skill
resource: agentmemory://observation/obs_mvdpyowd_410a4ff4ee29
tags: ["Nagios monitoring", "sanoid", "syncoid", "ZFS snapshot health checks", "Bash scripting", "observation"]
timestamp: 2026-10-18T11:05:31.782830+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 4
confidence: 1
---
# Summary

The skill_view tool returned the contents of the sanoid-syncoid-monitor.sh template, which implements a Bash-based Nagios probe for Sanoid health, capacity, and snapshot status. It combines multiple sanoid subcommand outputs into one line and exits with the worst severity observed, parsing CRIT/WARNING text since sanoid may exit 0 despite reporting problems.

## Facts
- Script is a Bash Nagios-compatible monitor for Sanoid and Syncoid ZFS operations
- Runs three checks via /usr/sbin/sanoid: --monitor-health, --monitor-capacity, --monitor-snapshots
- Exit codes follow Nagios convention: 0=OK, 1=WARNING, 2=CRITICAL, using worst-case across checks
- Parses CRIT/WARNING keywords from sanoid output even when sanoid exits 0
- Output is aggregated into a single status line with blank lines trimmed
- Source path: /Users/davec/.hermes/profiles/systems/skills/devops/sanoid-syncoid-operations/templates/sanoid-syncoid-monitor.sh

## Concepts
- Nagios monitoring
- sanoid
- syncoid
- ZFS snapshot health checks
- Bash scripting

## Files
- `templates/sanoid-syncoid-monitor.sh`

_Importance: 4 · Confidence: 1_
