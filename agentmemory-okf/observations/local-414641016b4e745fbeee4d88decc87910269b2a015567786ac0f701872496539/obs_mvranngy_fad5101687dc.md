---
type: CommandRun
title: Disable alvistack APT repository on pve
description: Archiving and disabling third-party Debian repository
resource: agentmemory://observation/obs_mvranngy_fad5101687dc
tags: ["APT repository management", "dpkg epoch", "Debian package management", "SSH remote execution", "commandrun"]
timestamp: 2026-10-27T23:05:48.939607+00:00
source: agentmemory
session_id: local-414641016b4e745fbeee4d88decc87910269b2a015567786ac0f701872496539
importance: 6
confidence: 1
---
# Summary

The agent executed a remote command via SSH to disable the alvistack APT repository on the pve host. This involved backing up the source list file to an archive directory and listing installed packages with epoch 100 to identify dependencies that might be affected by the change.

## Facts
- Repository file <etc/apt/sources.list.d/home:alvistack.list> was moved to an archive directory.
- The repository source is http://download.opensuse.org/repositories/home:/alvistack/Debian_12/
- Many installed packages (e.g., ansible, podman, ceph-common, cmake) use epoch 100, indicating they originated from this repository.
- The archive path is /root/apt-sources-archive-[date]

## Concepts
- APT repository management
- dpkg epoch
- Debian package management
- SSH remote execution

## Files
- `/etc/apt/sources.list.d/home:alvistack.list`

_Importance: 6 · Confidence: 1_
