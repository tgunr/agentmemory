---
type: subagent
title: Viewed zfs-storage-admin skill definition
description: skill_view returned full skill markdown content (truncated)
resource: agentmemory://observation/obs_mw52tmd4_ba95be900730
tags: ["ZFS storage administration", "zfs-mount-generator", "canmount=off vs mountpoint=none", "/etc/zfs/zpool.cache boot import", "sanoid syncoid replication", "Proxmox VE zfspool storage", "subagent"]
timestamp: 2026-11-06T14:35:16.981203+00:00
source: agentmemory
session_id: local-8c9f2a542e55ca80bab001f972e96a2257713dbbc4b2d519d9f4f5ab6a1839f3
importance: 5
confidence: 1
---
# Summary

The agent retrieved the full definition of the zfs-storage-admin skill, which is a operational runbook for ZFS storage administration covering pool mount auditing, boot import verification, and safe unmount/trimming procedures. The skill emphasizes evidence-based decisions (never infer mount need from pool name), distinguishes canmount=off from mountpoint=none, and documents read-only measurement commands plus reboot-safety verification via zpool.cache. This matters because it encodes production-risk ZFS operational policy the agent can apply.

## Facts
- Skill name: zfs-storage-admin, version 1.1.0, author: Hermes Agent, license: MIT
- Tags: zfs, storage, proxmox, sanoid, syncoid, mounts
- Related skills: network-infrastructure, service-debugging
- Purpose: auditing ZFS pool mounts or boot imports on Linux hosts (PVE/Debian, containers, replicas)
- Always-on rules include: prove dataset mount need with lsof/exports/PVE storage/services; zfs receive writes into unmounted datasets; trim with canmount=off not mountpoint=none; never unmount storage-driver roots or storages with attached guests; boot importability verified via /etc/zfs/zpool.cache not zpool list
- Procedures documented: A (measure mount topology, read-only), B (evidence checklist before unmounting), D (boot importability audit, referenced)
- Key issue identified: zfs-mount.service disabled + one .mount unit per dataset means zfs-mount-generator created per-dataset units causing shutdown stall and log spam
- Content output was truncated mid-Procedure B

## Concepts
- ZFS storage administration
- zfs-mount-generator
- canmount=off vs mountpoint=none
- /etc/zfs/zpool.cache boot import
- sanoid syncoid replication
- Proxmox VE zfspool storage

## Files
- `skill:zfs-storage-admin`

_Importance: 5 · Confidence: 1_
