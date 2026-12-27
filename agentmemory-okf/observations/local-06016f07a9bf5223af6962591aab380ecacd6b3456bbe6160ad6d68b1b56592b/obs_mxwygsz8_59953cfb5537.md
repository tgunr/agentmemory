---
type: CommandRun
title: Himalaya email read reveals Sanoid/Syncoid monitoring warnings
description: Ran himalaya message read --account default 369826 to inspect email 369826
resource: agentmemory://observation/obs_mxwygsz8_59953cfb5537
tags: ["himalaya email client", "Sanoid/Syncoid monitoring", "Proxmox VE backup warnings", "ZFS snapshots", "syncoid", "sanoid", "commandrun"]
timestamp: 2026-12-21T07:30:35.828443+00:00
source: agentmemory
session_id: local-06016f07a9bf5223af6962591aab380ecacd6b3456bbe6160ad6d68b1b56592b
importance: 5
confidence: 1
---
# Summary

A terminal command used himalaya to read email message 369826, returning a Sanoid/Syncoid monitoring alert. The email lists multiple backup failures on host pve, including inaccessible syncoid destinations on syncoid.polymicro.net and missing ZFS snapshots on tank datasets, indicating potential backup health issues that need attention.

## Facts
- Command: /opt/homebrew/bin/himalaya message read --account default 369826 2>&1 | head -50, exit code 0
- Email from root <davec@carltontc.com> to root@localhost, subject "Sanoid/Syncoid Monitoring: Warnings", dated Mon, 21 Dec 2026 00:00:30 -0600
- Warnings on pve: syncoid.polymicro.net destinations data1/data, data1/repository, data1/sources not accessible
- Warnings: no snapshots found on destination tank/alpha/media, tank/alpha/sites, tank/dpool
- Tool duration 1467 ms, status ok, task id cron:4146a8cc1cca:dd7b046ab5d846f7b36d9d36a2879f33

## Concepts
- himalaya email client
- Sanoid/Syncoid monitoring
- Proxmox VE backup warnings
- ZFS snapshots
- syncoid
- sanoid

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
