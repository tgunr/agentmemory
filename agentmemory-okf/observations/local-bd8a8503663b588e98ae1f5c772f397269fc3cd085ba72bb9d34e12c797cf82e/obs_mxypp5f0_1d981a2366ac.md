---
type: CommandRun
title: Read Sanoid/Syncoid monitoring emails via himalaya
description: Terminal command read emails 369927 and 369928 showing critical issues and warnings on pve
resource: agentmemory://observation/obs_mxypp5f0_1d981a2366ac
tags: ["Sanoid/Syncoid monitoring", "ZFS replication", "email CLI client", "himalaya", "commandrun"]
timestamp: 2026-12-22T13:00:41.004365+00:00
source: agentmemory
session_id: local-bd8a8503663b588e98ae1f5c772f397269fc3cd085ba72bb9d34e12c797cf82e
importance: 4
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to read two Sanoid/Syncoid monitoring emails from the default account. The first email reported critical issues with syncoid logs on pve, while the second reported warnings about inaccessible destinations and missing snapshots on several ZFS pools. The command completed successfully with exit code 0.

## Facts
- Executed: cd /tmp; /opt/homebrew/bin/himalaya message read --account default 369927 2&>1 | head -60; echo =====; /opt/homebrew/bin/himalaya message read --account default 369928 2&>1 | head -40
- Exit code: 0, duration: 2666ms, no errors
- Email 369927: Subject "Sanoid/Syncoid Monitoring: Critical Issues", critical errors found in recent syncoid logs on pve
- Email 369928: Subject "Sanoid/Syncoid Monitoring: Warnings", destinations data1/data, data1/repository, data1/sources not accessible; no snapshots on tank/alpha/media, tank/alpha/sites, tank/dpool
- Both emails from root <davec@carltontc.com> to root@localhost, dated Tue, 22 Dec 2026 00:00:30 -0600

## Concepts
- Sanoid/Syncoid monitoring
- ZFS replication
- email CLI client
- himalaya

_Importance: 4 · Confidence: 1_
