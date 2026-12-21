---
type: Observation
title: Loaded ZFS storage admin skill for pool mount and boot audit
description: Skill reference for auditing ZFS pool mounts, unmount safety, and reboot importability
resource: agentmemory://observation/obs_mw50b7n5_5f912aaf5e2a
tags: ["ZFS storage administration", "ZFS dataset mounting and canmount", "systemd mount units and zfs-mount-generator", "ZFS boot import and zpool.cache", "Proxmox storage and zfs receive replication", "observation"]
timestamp: 2026-11-06T13:24:58.858751+00:00
source: agentmemory
session_id: local-8ef33c32e52cde7148dacf6aa07a1ff93cd08abd254c0bb379729b950c6fd7ff
importance: 6
confidence: 1
---
# Summary

The agent loaded the zfs-storage-admin skill to guide audits of ZFS pool mounts and boot imports. The skill emphasizes evidence-based mount trimming, safe canmount settings, protection of active storage, and verification that pools are boot-importable before rebooting.

## Facts
- Skill zfs-storage-admin v1.1.0 by Hermes Agent, MIT, tagged zfs, storage, proxmox, sanoid, syncoid, and mounts; related skills are network-infrastructure and service-debugging.
- Core rule: a dataset's mount need must be proven with evidence, not inferred from the pool name such as a backup pool.
- zfs receive writes into an unmounted dataset, so a replication or backup target does not need a mountpoint; verify with one manual job before trimming.
- Trim mounts with canmount=off, not mountpoint=none; off still allows an explicit zfs mount for restores, while none blocks even that.
- Never unmount a storage-driver root or storage with attached guests, including podman or docker using the zfs driver, a PVE zfspool with pvesm list output, or anything with open files.
- Advisory tasks should recommend exact commands and rollback and apply only on request; destructive moves such as dataset removal, PVE storage redefinition, and container-storage repair need explicit confirmation.
- Boot importability is verified, not assumed: only pools in /etc/zfs/zpool.cache or reached by an explicit scan come up unattended, and zfs-import-scan is skipped when a cache file exists.
- Procedure A is read-only: count systemd mount units, list zfs datasets with canmount and mounted fields, and check zfs-mount.service and zfs-zed.service; zfs-mount.service disabled with one unit per dataset indicates zfs-mount-generator created many .mount units, causing slow shutdowns and hang risk.
- Before unmounting a pool, all four evidence checks must be negative: open files via lsof +D on the mountpoint, network exports, PVE storage, and services; the supplied procedure begins with lsof +D on the mountpoint.
- The skill identifies Procedure D for reboots or power cuts leaving pools missing, PVE storages inactive, or services running against empty mountpoint directories, but the retrieved content was truncated before those procedure details.

## Concepts
- ZFS storage administration
- ZFS dataset mounting and canmount
- systemd mount units and zfs-mount-generator
- ZFS boot import and zpool.cache
- Proxmox storage and zfs receive replication

## Files
- `/etc/zfs/zpool.cache`

_Importance: 6 · Confidence: 1_
