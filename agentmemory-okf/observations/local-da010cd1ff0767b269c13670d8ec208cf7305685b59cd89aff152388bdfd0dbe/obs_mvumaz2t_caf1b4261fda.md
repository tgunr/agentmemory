---
type: CommandRun
title: Check ZFS pool dpool status via SSH
description: Monitoring resilver status on pve host
resource: agentmemory://observation/obs_mvumaz2t_caf1b4261fda
tags: ["ZFS", "zpool status", "resilvering", "storage health monitoring", "commandrun"]
timestamp: 2026-10-30T06:55:11.377560+00:00
source: agentmemory
session_id: local-da010cd1ff0767b269c13670d8ec208cf7305685b59cd89aff152388bdfd0dbe
importance: 4
confidence: 1
---
# Summary

The command checked the health and resilver status of the ZFS pool 'dpool' on the remote host 'pve'. The resilver process has successfully completed with zero errors, and the pool is currently online and healthy.

## Facts
- Host: pve
- Pool Name: dpool
- Pool State: ONLINE
- Resilver Status: Completed (resilvered 22.7G in 00:14:03 with 0 errors)
- Pool Size: 1.81T, Allocation: 20.5G
- Warning: Some supported features are not enabled; requires 'zpool upgrade'

## Concepts
- ZFS
- zpool status
- resilvering
- storage health monitoring

## Files
- `dpool`

_Importance: 4 · Confidence: 1_
