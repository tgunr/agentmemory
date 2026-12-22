---
type: CommandRun
title: Syncoid log inspection via SSH revealed replication failures
description: SSH to pve.root examined /var/log/syncoid logs and config references
resource: agentmemory://observation/obs_mw0qbsbl_612b58cdb32e
tags: ["syncoid replication", "ZFS snapshot mismatches", "syncoid logs /var/log/syncoid", "syncoid.conf cron configuration", "commandrun"]
timestamp: 2026-11-03T13:34:24.793117+00:00
source: agentmemory
session_id: 20261030_014348_d4bddf
importance: 6
confidence: 1
---
# Summary

An SSH command to pve.root inspected syncoid replication logs to diagnose backup failures. The alpha/home/davec dataset cannot replicate because the target data1/home/davec exists without matching snapshots, causing syncoid to refuse destruction. Additional noise includes uninitialized value warnings at line 1538, network route failures to rsyncz.polymicro.net, mbuffer HOME warnings, and podman-layers replication errors, all indicating systemic syncoid health issues.

## Facts
- Host pve, date Tue Nov 3 07:34:24 AM CST 2026
- alpha/home/davec.log is 774981 bytes, dated Apr 19 2025
- Critical error: Target data1/home/davec exists but has no snapshots matching with alpha/home/davec; syncoid refuses to destroy existing target (1106 occurrences)
- 2812 occurrences of uninitialized value in numeric comparison at /usr/local/bin/syncoid line 1538
- 1806 occurrences of ssh: connect to host rsyncz.polymicro.net port 22: No route to host
- rpool/ROOT/pve-1.log contains 17306 INFO lines; 16299 mbuffer HOME environment variable warnings
- podman-layers.log shows 38 missing-snapshot-matching errors for tank/dpool/podman-layers vs dpool/podman
- Config references alpha/home or home/davec found in /etc/syncoid/syncoid.conf or /etc/cron.d/*

## Concepts
- syncoid replication
- ZFS snapshot mismatches
- syncoid logs /var/log/syncoid
- syncoid.conf cron configuration

## Files
- `/var/log/syncoid/alpha/home/davec.log`
- `/var/log/syncoid/rpool/ROOT/pve-1.log`
- `/var/log/syncoid/podman-layers.log`
- `/etc/syncoid/syncoid.conf`
- `/etc/cron.d/*`
- `/usr/local/bin/syncoid`

_Importance: 6 · Confidence: 1_
