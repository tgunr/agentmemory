---
type: CommandRun
title: Read Sanoid/Syncoid monitoring emails via himalaya CLI
description: terminal command read emails 370020 and 370019 from default account
resource: agentmemory://observation/obs_mxztcg0b_b196322b0df6
tags: ["himalaya email CLI", "Sanoid/Syncoid monitoring", "ZFS replication", "Proxmox", "commandrun"]
timestamp: 2026-12-23T07:30:32.843712+00:00
source: agentmemory
session_id: local-30e5dccc40c5149e88149f8b1bbf5370b30edda6468ea21d53982a120a9e2c20
importance: 4
confidence: 1
---
# Summary

The agent used the himalaya email CLI to read two monitoring messages from the default account. Message 370020 reports critical syncoid errors on pve, while 370019 lists multiple unreachable replication destinations and missing ZFS snapshots, indicating backup/replication failures on the Proxmox host.

## Facts
- Executed: /opt/homebrew/bin/himalaya message read --account default 370020 and 370019
- Email 370020 subject: Sanoid/Syncoid Monitoring: Critical Issues; body reports errors found in recent syncoid logs on pve
- Email 370019 subject: Sanoid/Syncoid Monitoring: Warnings
- Warnings list inaccessible destinations root@syncoid.polymicro.net:data1/data, data1/repository, data1/sources
- Warnings list missing snapshots on tank/alpha/media, tank/alpha/sites, tank/dpool
- Command completed with exit code 0 and no error

## Concepts
- himalaya email CLI
- Sanoid/Syncoid monitoring
- ZFS replication
- Proxmox

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
