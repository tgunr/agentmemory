---
type: CommandRun
title: Himalaya email read reveals Sanoid/Syncoid monitoring alerts
description: Terminal command read messages 369927 and 369928 showing critical errors and warnings on pve
resource: agentmemory://observation/obs_mxyj9dov_e33532f674d6
tags: ["Sanoid/Syncoid monitoring", "ZFS snapshots", "email monitoring", "himalaya email client", "backup health alerts", "commandrun"]
timestamp: 2026-12-22T10:00:27.535857+00:00
source: agentmemory
session_id: local-3d7bceb6071728f3169efd1f56e2d89ea76550466bd4a839f92db9bcd4ab9cad
importance: 5
confidence: 1
---
# Summary

A terminal command used the himalaya email client to read two monitoring emails about Sanoid/Syncoid backup status on the pve host. The first email flags critical errors in syncoid logs, while the second details warnings about unreachable backup destinations on syncoid.polymicro.net and absent ZFS snapshots across several datasets. The command completed successfully, surfacing actionable backup health information.

## Facts
- Command used himalaya at /opt/homebrew/bin/himalaya to read emails via --account default
- Message 369927 subject: "Sanoid/Syncoid Monitoring: Critical Issues" — reports errors found in recent syncoid logs on pve
- Message 369928 subject: "Sanoid/Syncoid Monitoring: Warnings" — lists multiple inaccessible destinations and missing snapshots
- Inaccessible destinations: root@syncoid.polymicro.net:data1/data, data1/repository, data1/sources
- Missing snapshots on destinations: tank/alpha/media, tank/alpha/sites, tank/dpool
- Emails dated Tue, 22 Dec 2026 00:00:30 -0600, from root <davec@carltontc.com> to root@localhost
- Command exit code: 0, duration: 2636 ms, no error

## Concepts
- Sanoid/Syncoid monitoring
- ZFS snapshots
- email monitoring
- himalaya email client
- backup health alerts

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
