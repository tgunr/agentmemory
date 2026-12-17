---
type: CommandRun
title: Inspect Systemd Units and ZFS Mounts
description: Remote inspection of Plex, Suricata, and ZFS mount status via SSH
resource: agentmemory://observation/obs_mvsavhnz_e562c3fefd01
tags: ["systemd unit dependencies", "ZFS mount units", "service orchestration", "remote administration", "commandrun"]
timestamp: 2026-10-28T15:59:40.837830+00:00
source: agentmemory
session_id: local-03df3b8fbea0cd363df33aa504e53e0f929b740c314800b2ba1abab0d9be7856
importance: 4
confidence: 1
---
# Summary

The user executed a multi-command SSH string to audit the service dependencies of Plex and Suricata, verify the status of ZFS-backed mount units, and check for the ZFS cache directory. This provides visibility into the infrastructure's service orchestration and storage mounting state.

## Facts
- Plex service (plexmediaserver.service) depends on network.target and network-online.target.
- Suricata-update service depends on network.target and wants suricata.service.
- ZFS mount units for 'alpha' datasets are active and mounted (e.g., /alpha/applications, /alpha/data/atuin).
- /etc/zfs/zfs-list.cache/ directory does not exist on the remote host.

## Concepts
- systemd unit dependencies
- ZFS mount units
- service orchestration
- remote administration

## Files
- `/etc/zfs/zfs-list.cache/`

_Importance: 4 · Confidence: 1_
