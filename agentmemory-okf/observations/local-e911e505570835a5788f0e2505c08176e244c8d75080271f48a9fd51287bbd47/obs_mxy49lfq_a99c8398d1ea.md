---
type: CommandRun
title: Read Sanoid/Syncoid monitoring emails via himalaya
description: Terminal command read messages 369827 and 369826 from default mail account
resource: agentmemory://observation/obs_mxy49lfq_a99c8398d1ea
tags: ["himalaya email client", "Sanoid/Syncoid monitoring", "ZFS replication alerts", "commandrun"]
timestamp: 2026-12-22T03:00:43.334850+00:00
source: agentmemory
session_id: local-e911e505570835a5788f0e2505c08176e244c8d75080271f48a9fd51287bbd47
importance: 4
confidence: 1
---
# Summary

A terminal command read two monitoring emails through the himalaya CLI email client. The emails, both from root@localhost dated 2026-12-21, report critical issues and warnings from Sanoid/Syncoid ZFS replication monitoring on host pve, including inaccessible remote destinations on syncoid.polymicro.net and missing snapshots on local tank datasets. The command completed successfully with exit code 0.

## Facts
- Command used himalaya message read --account default for message IDs 369827 and 369826
- Message 369827 subject: "Sanoid/Syncoid Monitoring: Critical Issues" — reports errors in recent syncoid logs on pve
- Message 369826 subject: "Sanoid/Syncoid Monitoring: Warnings" — lists 6 issues across destinations on syncoid.polymicro.net and local tank pools
- Warning destinations include data1/data, data1/repository, data1/sources (remote) and tank/alpha/media, tank/alpha/sites, tank/dpool (local) — all inaccessible or missing snapshots
- Command exited with code 0, no error, duration 1880 ms
- Task ID: cron:4146a8cc1cca:2fb26c63567c408ea2a3bbf870f923a3

## Concepts
- himalaya email client
- Sanoid/Syncoid monitoring
- ZFS replication alerts

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
