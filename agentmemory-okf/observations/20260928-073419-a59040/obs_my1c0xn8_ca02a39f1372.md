---
type: CommandRun
title: Counted ZFS autosnap snapshots via SSH
description: Ran remote command on pve.root to count tank/alpha/data snapshots and inspect sanoid.conf
resource: agentmemory://observation/obs_my1c0xn8_ca02a39f1372
tags: ["ZFS snapshots", "autosnap", "sanoid", "SSH remote execution", "commandrun"]
timestamp: 2026-12-24T09:01:14.708404+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 4
confidence: 1
---
# Summary

A terminal command was executed over SSH to pve.root to count ZFS autosnap snapshots recursively on tank/alpha/data and inspect relevant sanoid.conf sections. The output confirmed 63 autosnap snapshots exist. Configuration snippets revealed template-based retention settings including template_daily overrides. This is an inspection/diagnostic operation with no system changes.

## Facts
- 63 autosnap snapshots found for tank/alpha/data dataset
- Command ran over SSH with ConnectTimeout=8 and overall timeout 40 seconds
- ZFS snapshot names parsed with awk to extract timestamp prefix before underscore
- sanoid.conf contains template_daily section with retention settings
- Exit code 0, no error

## Concepts
- ZFS snapshots
- autosnap
- sanoid
- SSH remote execution

## Files
- `/etc/sanoid/sanoid.conf`

_Importance: 4 · Confidence: 1_
