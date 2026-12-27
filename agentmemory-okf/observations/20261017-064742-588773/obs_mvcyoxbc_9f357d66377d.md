---
type: file_edit
title: Updated Sanoid/Syncoid operations skill and monitor template
description: skill_manage patched sanoid-syncoid-operations and created templates/sanoid-syncoid-monitor.sh
resource: agentmemory://observation/obs_mvcyoxbc_9f357d66377d
tags: ["Sanoid snapshot monitoring", "Syncoid replication", "systemd timer/service troubleshooting", "Nagios exit codes", "Bash monitoring script", "ZFS datasets", "file_edit"]
timestamp: 2026-10-17T22:22:06.500866+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 7
confidence: 1
---
# Summary

The skill was updated with troubleshooting and remediation steps for Sanoid/Syncoid replication-target monitoring, a killed syncoid-runner service, and a missing systemd monitor script. A reusable Bash monitor template was added to the skill, which aggregates Sanoid checks and returns the worst Nagios severity.

## Facts
- skill_manage reported success with operations_applied=3; it patched the sanoid-syncoid-operations skill twice and wrote templates/sanoid-syncoid-monitor.sh.
- Patch added guidance to set option_exclude_datasets = "dpool/podman/*" in the sanoid/syncoid block, regenerate /etc/cron.d/syncoid-jobs, and truncate the multi-GB log.
- Skill notes that dpool/docker and dpool/podman are replication targets, so sanoid --monitor-snapshots correctly reporting no daily snapshots is expected; validate via syncoid stamps and do not add local autosnaps to replication targets.
- Added recovery for syncoid-runner.service failing with Result: signal / code=killed, signal=TERM: run systemctl reset-failed syncoid-runner.service, truncate the runaway /var/log/syncoid log, start syncoid-runner.timer, and verify the service reaches success because the timer will not self-heal while the service is failed.
- Added diagnosis for sanoid-syncoid-monitor.service failing with exit 203/EXEC because /usr/local/bin/sanoid-syncoid-monitor.sh is not shipped by the sanoid package (dpkg -L sanoid will not list it); create the script, chmod 755, systemctl daemon-reload, start the service, and restart the timer.
- Monitor script must aggregate sanoid --monitor-health, --monitor-capacity, and --monitor-snapshots individually because sanoid --monitor is ambiguous, and return the worst-case Nagios exit code.
- Created templates/sanoid-syncoid-monitor.sh as a bash aggregator with exit codes 0 OK, 1 WARNING, 2 CRITICAL; it invokes sanoid subcommands with --quiet and parses CRIT/WARNING text because sanoid may exit 0 while printing severity lines.
- An initial lint warning flagged a dangling reference to templates/sanoid-syncoid-monitor.sh; the subsequent write_file created that template, resolving the reference.

## Concepts
- Sanoid snapshot monitoring
- Syncoid replication
- systemd timer/service troubleshooting
- Nagios exit codes
- Bash monitoring script
- ZFS datasets

## Files
- `templates/sanoid-syncoid-monitor.sh`

_Importance: 7 · Confidence: 1_
