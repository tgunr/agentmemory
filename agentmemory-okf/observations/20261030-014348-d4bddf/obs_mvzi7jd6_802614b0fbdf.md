---
type: CommandRun
title: ZFS replication audit on pve host via syncoid config
description: Python audit script executed over SSH to check ZFS snapshot targets
resource: agentmemory://observation/obs_mvzi7jd6_802614b0fbdf
tags: ["ZFS replication", "syncoid", "ZFS snapshots", "SSH remote execution", "commandrun"]
timestamp: 2026-11-02T16:59:23.456888+00:00
source: agentmemory
session_id: 20261030_014348_d4bddf
importance: 6
confidence: 1
---
# Summary

A Python audit script was generated locally, transferred to pve.root, and executed to validate ZFS replication targets defined in /etc/syncoid/syncoid.conf. The script checks whether target datasets exist and whether common snapshots exist between source and target. Several replication relationships were flagged as NOCOMMON (missing shared snapshots) or NOTARGET (target dataset absent), indicating broken or incomplete ZFS send/recv replication paths on the pve host.

## Facts
- Audit script written to /tmp/audit.py locally and copied to pve.root:/tmp/audit.py via scp
- Script executed on host 'pve' via SSH command: python3 /tmp/audit.py
- Script reads /etc/syncoid/syncoid.conf using configparser with strict=False
- Sections starting with 'template' are skipped; sections with ':' in destination_1 are skipped
- Results include NOCOMMON for alpha/media/downloads, alpha/media/photoprism, dpool/podman (no common snapshots between source and target)
- Results include NOTARGET for many dpool/podman/* subdatasets (target dataset does not exist on target pool)
- Output was truncated after showing multiple NOTARGET entries for dpool/podman datasets

## Concepts
- ZFS replication
- syncoid
- ZFS snapshots
- SSH remote execution

## Files
- `/tmp/audit.py`
- `/etc/syncoid/syncoid.conf`

_Importance: 6 · Confidence: 1_
