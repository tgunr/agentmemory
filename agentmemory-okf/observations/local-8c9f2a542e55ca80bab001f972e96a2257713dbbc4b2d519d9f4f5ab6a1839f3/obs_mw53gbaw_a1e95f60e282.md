---
type: Observation
title: Viewed zfs-storage-admin skill documentation
description: skill_view retrieved ZFS pool mount and boot import audit procedures
resource: agentmemory://observation/obs_mw53gbaw_a1e95f60e282
tags: ["ZFS pool mount auditing", "canmount vs mountpoint", "zfs-import-scan and zpool.cache boot import", "zfs-mount-generator per-dataset mount units", "Proxmox VE storage", "sanoid syncoid replication", "observation"]
timestamp: 2026-11-06T14:52:55.732082+00:00
source: agentmemory
session_id: local-8c9f2a542e55ca80bab001f972e96a2257713dbbc4b2d519d9f4f5ab6a1839f3
importance: 4
confidence: 1
---
# Summary

The agent viewed the zfs-storage-admin skill, which documents procedures for auditing ZFS pool mounts and boot imports on Proxmox/Debian hosts. The skill covers evidence-based unmount decisions, canmount versus mountpoint semantics, replication target handling, and boot cache verification through Procedures A, B, and D.

## Facts
- Skill name: zfs-storage-admin, version 1.1.0, author Hermes Agent, license MIT
- Tags: zfs, storage, proxmox, sanoid, syncoid, mounts; related skills: network-infrastructure, service-debugging
- Purpose: auditing ZFS pool mounts or boot imports on Linux hosts (PVE/Debian, containers, replicas)
- Always-on rule: trim with canmount=off, not mountpoint=none; off allows explicit zfs mount, none blocks it
- zfs receive writes into unmounted datasets, so replication/backup targets never need a mountpoint
- Boot importability depends on /etc/zfs/zpool.cache; zfs-import-scan is skipped when cache file exists
- Procedure A measures mount topology read-only via systemctl mount units and zfs list
- Procedure B requires four negative checks (open files, network export, etc.) before unmounting a pool
- Disabled zfs-mount.service with one .mount unit per dataset indicates zfs-mount-generator created per-dataset units causing shutdown stall

## Concepts
- ZFS pool mount auditing
- canmount vs mountpoint
- zfs-import-scan and zpool.cache boot import
- zfs-mount-generator per-dataset mount units
- Proxmox VE storage
- sanoid syncoid replication

## Files
- `zfs-storage-admin`

_Importance: 4 · Confidence: 1_
