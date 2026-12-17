---
type: CommandRun
title: Inspect ZFS datasets and mount status on pve
description: Remote SSH command to check ZFS mounts and filesystem usage
resource: agentmemory://observation/obs_mvzjuktm_c104236c304c
tags: ["ZFS", "remote execution", "mount points", "filesystem usage", "commandrun"]
timestamp: 2026-11-02T17:45:18.055580+00:00
source: agentmemory
session_id: 20261030_014348_d4bddf
importance: 4
confidence: 1
---
# Summary

The user executed a remote SSH command to verify the mounting status of specific ZFS datasets. The output confirms that both the primary podman dataset and its old snapshot/dataset are mounted and active.

## Facts
- Host is 'pve'
- ZFS dataset 'tank/dpool/podman' is mounted at /tank/dpool/podman
- ZFS dataset 'tank/dpool/podman.old-20261102' is mounted at /tank/dpool/podman.old-20261102
- fuser shows the kernel is currently using the /tank/dpool/podman mount point

## Concepts
- ZFS
- remote execution
- mount points
- filesystem usage

## Files
- `/tank/dpool/podman`
- `/tank/dpool/podman.old-20261102`

_Importance: 4 · Confidence: 1_
