---
type: CommandRun
title: Listed recent ZFS snapshots on Proxmox host via SSH
description: Checked tank/alpha/media, tank/alpha/sites, and dpool for latest snapshots
resource: agentmemory://observation/obs_my15o9se_2a356f408a9e
tags: ["ZFS snapshots", "syncoid", "autosnap", "Proxmox", "SSH remote execution", "commandrun"]
timestamp: 2026-12-24T06:03:26.222151+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 2
confidence: 1
---
# Summary

A remote SSH command listed the three newest ZFS snapshots per dataset on the Proxmox host. The results confirm active syncoid and autosnap snapshot schedules across media, sites, and container datasets.

## Facts
- SSH command run with timeout 40 to pve.root; exit code 0, no errors.
- tank/alpha/media snapshots: plex@syncoid_pve_2026-12-24_06:00:51-GMT00:00, tv@syncoid_pve_2026-12-24_06:00:55-GMT00:00, videos@syncoid_pve_2026-12-24_06:00:58-GMT00:00.
- tank/alpha/sites snapshots: cc@autosnap_2026-12-24_00:00:27_daily, cc@autosnap_2026-12-24_06:00:04_hourly, cc@syncoid_pve_2026-12-24_06:01:27-GMT00:00.
- dpool snapshots: containers@syncoid_pve_2026-12-24_06:01:51-GMT00:00, podman@syncoid_pve_2026-12-24_06:01:53-GMT00:00, podman-test@syncoid_pve_2026-12-24_06:01:55-GMT00:00.

## Concepts
- ZFS snapshots
- syncoid
- autosnap
- Proxmox
- SSH remote execution

_Importance: 2 · Confidence: 1_
