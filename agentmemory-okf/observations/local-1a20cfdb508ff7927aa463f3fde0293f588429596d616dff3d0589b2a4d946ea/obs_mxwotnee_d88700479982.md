---
type: CommandRun
title: Read Sanoid/Syncoid monitoring alert emails via himalaya
description: Retrieved messages 369766 and 369767 from default account reporting PVE replication errors and warnings
resource: agentmemory://observation/obs_mxwotnee_d88700479982
tags: ["Sanoid/Syncoid monitoring", "ZFS replication", "himalaya CLI email client", "commandrun"]
timestamp: 2026-12-21T03:00:38.966330+00:00
source: agentmemory
session_id: local-1a20cfdb508ff7927aa463f3fde0293f588429596d616dff3d0589b2a4d946ea
importance: 5
confidence: 1
---
# Summary

A terminal command read two Sanoid/Syncoid monitoring emails from the local mail spool using the himalaya CLI. The messages report critical errors in syncoid logs on pve and multiple warnings about inaccessible ZFS replication destinations on syncoid.polymicro.net plus missing snapshots on tank datasets, indicating backup/replication health issues that need attention.

## Facts
- Command used himalaya message read --account default for IDs 369766 and 369767
- Message 369766 subject: "Sanoid/Syncoid Monitoring: Critical Issues" - errors found in recent syncoid logs on pve
- Message 369767 subject: "Sanoid/Syncoid Monitoring: Warnings" - destinations root@syncoid.polymicro.net:data1/data, data1/repository, data1/sources not accessible
- Missing snapshots reported on tank/alpha/media, tank/alpha/sites, tank/dpool
- Command completed successfully with exit_code 0, duration 2265ms
- Tool call ID: call_cde2a10097ec1cc580c06de6; task ID: cron:4146a8cc1cca:00e58c0b058445b7ac32e853530e476e

## Concepts
- Sanoid/Syncoid monitoring
- ZFS replication
- himalaya CLI email client

## Files
- `~/.hermes/cache/scratch`

_Importance: 5 · Confidence: 1_
