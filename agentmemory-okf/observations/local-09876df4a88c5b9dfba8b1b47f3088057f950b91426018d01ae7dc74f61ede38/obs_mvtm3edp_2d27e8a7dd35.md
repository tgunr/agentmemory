---
type: discovery
title: Skill Discovery: plex-update-pveroot
description: Documentation for managing Plex Media Server on Proxmox host
resource: agentmemory://observation/obs_mvtm3edp_2d27e8a7dd35
tags: ["systemd service management", "APT repository migration", "Proxmox host administration", "ZFS snapshots", "Debian package management", "pve.root", "discovery"]
timestamp: 2026-10-29T14:01:31.785191+00:00
source: agentmemory
session_id: local-09876df4a88c5b9dfba8b1b47f3088057f950b91426018d01ae7dc74f61ede38
importance: 7
confidence: 1
---
# Summary

The agent retrieved a specialized skill for updating or repairing Plex Media Server running on the Proxmox (`pve.root`) host. The skill contains critical instructions regarding repository migration, systemd service recovery, and filesystem permissions to prevent host-wide package management failures.

## Facts
- Plex runs natively on the Proxmox host (Debian 12) as a systemd unit, not in a VM or container.
- The Plex APT repository recently moved from downloads.plex.tv to repo.plex.tv; a broken repo blocks all host apt commands.
- Plex service failures often require `systemctl reset-failed` due to systemd lockout (StartLimitBurst).
- Crucial configuration: `TMPDIR` must be writable by the `plex` user (e.g., `/tank/plex-transcoding`).
- ZFS snapshots are required before upgrades due to one-way Plex DB migrations.

## Concepts
- systemd service management
- APT repository migration
- Proxmox host administration
- ZFS snapshots
- Debian package management
- pve.root

## Files
- `/etc/apt/sources.list.d/plex.list`
- `/usr/share/keyrings/plexmediaserver.gpg`
- `/etc/apt/keyrings/plexmediaserver.v2.gpg`

_Importance: 7 · Confidence: 1_
