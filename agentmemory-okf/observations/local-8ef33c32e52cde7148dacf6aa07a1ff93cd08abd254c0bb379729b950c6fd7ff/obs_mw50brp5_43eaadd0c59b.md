---
type: file_write
title: Created podman-on-ZFS storage admin reference
description: Skill zfs-storage-admin wrote and patched references/podman-store-on-zfs.md
resource: agentmemory://observation/obs_mw50brp5_43eaadd0c59b
tags: ["podman graphdriver", "ZFS storage", "storage.conf", "volume migration", "image pinning", "zfs snapshot", "file_write"]
timestamp: 2026-11-06T13:25:24.854728+00:00
source: agentmemory
session_id: local-8ef33c32e52cde7148dacf6aa07a1ff93cd08abd254c0bb379729b950c6fd7ff
importance: 5
confidence: 1
---
# Summary

The zfs-storage-admin skill captured a runbook for diagnosing and moving podman storage on ZFS, covering graphdriver diagnosis, fresh-dataset reproduction, safe driver migration with volume copying, and pinning stateful image tags. The write and patch to the reference document both succeeded, making the knowledge available for future storage incidents.

## Facts
- Skill zfs-storage-admin reference saved to references/podman-store-on-zfs.md; write plus patch both succeeded (operations_applied: 2).
- Diagnosis order: check graph driver/root with podman info, dataset mount with findmnt, registry reachability with curl to registry-1.docker.io; failures of even busybox indicate storage/driver, not app image.
- Reproduce against a fresh dataset (zfs create dpool/podman-test, --root /dpool/podman-test --runroot /run/podman-test --storage-driver=zfs) and compare with overlay; a failing new zfs target proves kernel/driver incompatibility while passing overlay justifies switching.
- Symptom "cleaning up after pivot: remove /.pivot_rootNNN: device or resource busy" on every layer apply means the zfs graphdriver cannot unpack layers on this kernel; overlay works and stateful volumes (plain directories in the dataset) are unaffected.
- Driver switch requires a fresh graphroot because the store database records the driver; podman info errors with "database file … uses driver X, not Y … delete the local files", so point the new driver at a new dataset and copy volumes, keeping the old dataset for rollback.
- Migration: tar volume tree to a different pool and zfs snapshot dataset-backed data before podman system reset (which destroys volumes); create mountpoint with zfs create -o mountpoint=/<newroot> <ds>; back up storage.conf, verify podman info/pull/run before recreating stacks.
- Volume copy path is one level deeper: payload lives in <oldroot>/volumes/<name>/_data/ and must be copied into the volume mountpoint; copying <old>/volumes/<name>/. nests _data/_data and leaves containers on empty volumes (postgres init or "directory exists but is not empty").
- Verify volumes with find <dir> -type f | wc -l on both sides; du -sh right after cp is unreliable and can look truncated. Skip 64-hex anonymous volume names unless owned by a container and delete the stray backingFsBlockDev volume from the driver switch.
- Pin stateful images: latest is a scheduled outage; qdrant panicked on "unknown variant 'rocks_db'" after dropping a legacy payload-index variant, while a too-old tag fails with "invalid type: sequence, expected a map" reading newer collection metadata; snapshot the dataset before upgrades.

## Concepts
- podman graphdriver
- ZFS storage
- storage.conf
- volume migration
- image pinning
- zfs snapshot

## Files
- `references/podman-store-on-zfs.md`

_Importance: 5 · Confidence: 1_
