---
type: CommandRun
title: Inspect ZFS pool structure on pve
description: Remote SSH execution to list dpool children and docker datasets
resource: agentmemory://observation/obs_mvdplvzk_2e413a9e1be9
tags: ["ZFS datasets", "podman storage", "docker storage", "ZFS hierarchy", "commandrun"]
timestamp: 2026-10-18T10:55:34.445878+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 4
confidence: 1
---
# Summary

The user executed a remote SSH command to inspect the ZFS hierarchy on the 'pve' host. This was done to identify the storage layout for container engines, revealing active podman datasets and a docker dataset within the dpool.

## Facts
- ZFS pool 'dpool' contains 'dpool/docker' and 'dpool/podman' datasets.
- Multiple podman datasets exist under 'dpool/podman/' using long hexadecimal names.
- The command confirmed 'dpool/docker' exists via 'zfs list'.

## Concepts
- ZFS datasets
- podman storage
- docker storage
- ZFS hierarchy

## Files
- `dpool/docker`
- `dpool/podman`

_Importance: 4 · Confidence: 1_
