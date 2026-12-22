---
type: CommandRun
title: Proxmox storage.cfg read via SSH on pve.local
description: Remote inspection of storage definitions on the Proxmox host
resource: agentmemory://observation/obs_mw51tqzz_ce24859f1c58
tags: ["Proxmox VE storage", "ZFS zfspool", "storage.cfg", "SSH remote command", "commandrun"]
timestamp: 2026-11-06T14:07:23.372472+00:00
source: agentmemory
session_id: local-8ef33c32e52cde7148dacf6aa07a1ff93cd08abd254c0bb379729b950c6fd7ff
importance: 6
confidence: 1
---
# Summary

An SSH command queried /etc/pve/storage.cfg on pve.local to enumerate available storage targets. Four storage entries were found: one directory-backed local storage and three ZFS-backed pools. This mapping is useful for deciding where VM images or container storage should be allocated.

## Facts
- SSH command to pve.local exited 0 with no error.
- Directory storage "local" uses path /var/lib/vz and content types backup,iso,vztmpl.
- ZFS pool storage "local-zfs" uses pool rpool/data with content rootdir,images.
- ZFS pool storage "vm-tank" uses pool tank/vm with content rootdir,images.
- ZFS pool storage "vm-beta" uses pool beta/vm with content rootdir,images.

## Concepts
- Proxmox VE storage
- ZFS zfspool
- storage.cfg
- SSH remote command

## Files
- `/etc/pve/storage.cfg`

_Importance: 6 · Confidence: 1_
