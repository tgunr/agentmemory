---
type: FileRead
title: Read Proxmox upgrade planning reference
description: Accessing discovery recipes for Proxmox VE host administration
resource: agentmemory://observation/obs_mvsb3wm0_94a3b52947c7
tags: ["Proxmox VE upgrade", "Debian codenames", "package version comparison", "repository health check", "pve-manager", "proxmox-kernel", "fileread"]
timestamp: 2026-10-28T16:06:13.461863+00:00
source: agentmemory
session_id: local-03df3b8fbea0cd363df33aa504e53e0f929b740c314800b2ba1abab0d9be7856
importance: 5
confidence: 1
---
# Summary

The agent read a reference document containing technical recipes for auditing and planning Proxmox VE upgrades. This includes methods to check package versions across different Debian codenames (bookworm, trixie) and verify repository availability.

## Facts
- Upgrade planning requires comparing three axes: hypervisor (pve-manager), kernel (proxmox-kernel-*), and storage (zfsutils-linux).
- A common mistake is misidentifying 'out of date' status; one must distinguish between being patched within a branch vs. being on an older distribution codename.
- Kernel package names changed from pve-kernel-* to proxmox-kernel-* between older and newer PVE versions.
- A shell recipe is provided to probe Proxmox repositories for the latest versions of specific packages without adding repos.
- Checking repository health involves verifying HTTP status codes for all sites in `apt-get indextargets` to avoid false-positive host-wide repo errors.

## Concepts
- Proxmox VE upgrade
- Debian codenames
- package version comparison
- repository health check
- pve-manager
- proxmox-kernel

## Files
- `references/upgrade-planning.md`

_Importance: 5 · Confidence: 1_
