---
type: CommandRun
title: Diagnostic pmxcfs startup shows no /etc/pve mount and waiting for quorum
description: SSH diagnostic on pve.local
resource: agentmemory://observation/obs_mw4zzg6g_193d0ed03d88
tags: ["Proxmox VE", "pmxcfs", "pve-cluster", "FUSE mount", "quorum", "cluster filesystem", "commandrun"]
timestamp: 2026-11-06T13:15:50.052654+00:00
source: agentmemory
session_id: local-8ef33c32e52cde7148dacf6aa07a1ff93cd08abd254c0bb379729b950c6fd7ff
importance: 6
confidence: 1
---
# Summary

SSH diagnostics on pve.local show the Proxmox cluster filesystem has not mounted /etc/pve. The pve-cluster service is repeatedly waiting for the pmxcfs mount and quorum, while a manual pmxcfs run only resolved the node's default IPv6 link-local address without completing startup.

## Facts
- /etc/pve is an empty directory with no pmxcfs FUSE mount.
- mount output has no /etc/pve entry; only fusectl, lxcfs, and gvfsd-fuse are present.
- journalctl shows repeated "waiting for pmxcfs mount to appear and get quorate...".
- Manual `/usr/bin/pmxcfs -l` only reported resolving node name 'pve' to fe80::ae1f:6bff:fe8d:3620.
- The diagnostic command exited with status 0.

## Concepts
- Proxmox VE
- pmxcfs
- pve-cluster
- FUSE mount
- quorum
- cluster filesystem

_Importance: 6 · Confidence: 1_
