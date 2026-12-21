---
type: CommandRun
title: himalaya email read shows Sanoid/Syncoid ZFS warnings
description: Terminal command execution via post_tool_call hook
resource: agentmemory://observation/obs_mxwxe7tn_1c20508397c7
tags: ["Sanoid Syncoid ZFS replication monitoring", "himalaya email CLI", "ZFS snapshot monitoring", "commandrun"]
timestamp: 2026-12-21T07:00:35.483166+00:00
source: agentmemory
session_id: local-ba93f8c4ee7a218b47b0d8591fb82f4d8adf47a7e1c7804ee5a0ab4aba47f11b
importance: 5
confidence: 1
---
# Summary

A terminal command read email message 369826 via himalaya CLI, revealing Sanoid/Syncoid ZFS replication monitoring warnings. Multiple destinations on syncoid.polymicro.net are inaccessible and several snapshot datasets are missing, indicating backup/replication failures on the PVE host.

## Facts
- Command: /opt/homebrew/bin/himalaya message read --account default 369826 2&>1 | head -25
- Exit code: 0, duration: 1005ms, status: ok
- Email from root <davec@carltontc.com> to root@localhost
- Subject: Sanoid/Syncoid Monitoring: Warnings
- Date: Mon, 21 Dec 2026 00:00:30 -0600
- Warnings: pve destinations root@syncoid.polymicro.net:data1/data, data1/repository, data1/sources not accessible
- Warnings: No snapshots found on tank/alpha/media, tank/alpha/sites, tank/dpool

## Concepts
- Sanoid Syncoid ZFS replication monitoring
- himalaya email CLI
- ZFS snapshot monitoring

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
