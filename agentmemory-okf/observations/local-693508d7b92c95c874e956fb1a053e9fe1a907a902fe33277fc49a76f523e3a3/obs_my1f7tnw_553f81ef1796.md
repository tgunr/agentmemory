---
type: CommandRun
title: Read Sanoid/Syncoid monitoring emails 370125 and 370126
description: Cron job used himalaya to read two monitoring reports from the default mail account
resource: agentmemory://observation/obs_my1f7tnw_553f81ef1796
tags: ["himalaya mail client CLI", "Sanoid/Syncoid", "ZFS snapshots", "backup replication monitoring", "cron job", "commandrun"]
timestamp: 2026-12-24T10:30:34.988052+00:00
source: agentmemory
session_id: local-693508d7b92c95c874e956fb1a053e9fe1a907a902fe33277fc49a76f523e3a3
importance: 5
confidence: 1
---
# Summary

A cron-triggered terminal command used the himalaya mail client to read two Sanoid/Syncoid monitoring emails from the default account. One report flagged critical syncoid log errors on pve, while the other documented destination access failures and missing ZFS snapshots across several dataset paths. These indicate backup replication problems that likely need investigation.

## Facts
- Command ran /opt/homebrew/bin/himalaya message read --account default for message IDs 370125 and 370126, piping through head -30; exit code 0 with no error.
- Message 370125, subject "Sanoid/Syncoid Monitoring: Critical Issues", reports that errors were found in recent syncoid logs on host pve.
- Message 370126, subject "Sanoid/Syncoid Monitoring: Warnings", lists: destination root@syncoid.polymicro.net:data1/data not accessible; no snapshots on tank/alpha/media; destination root@syncoid.polymicro.net:data1/repository not accessible; no snapshots on tank/alpha/sites; destination root@syncoid.polymicro.net:data1/sources not accessible; no snapshots on tank/dpool.

## Concepts
- himalaya mail client CLI
- Sanoid/Syncoid
- ZFS snapshots
- backup replication monitoring
- cron job

_Importance: 5 · Confidence: 1_
