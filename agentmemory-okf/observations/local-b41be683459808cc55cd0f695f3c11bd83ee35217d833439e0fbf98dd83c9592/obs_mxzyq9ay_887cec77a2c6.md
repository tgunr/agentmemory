---
type: discovery
title: Sanoid/Syncoid replication critical issues on pve
description: ZFS offsite replication failing; destination unreachable and no snapshots present
resource: agentmemory://observation/obs_mxzyq9ay_887cec77a2c6
tags: ["ZFS replication", "Sanoid/Syncoid", "offsite backup", "pve backup alert", "discovery"]
timestamp: 2026-12-23T10:01:15.418278+00:00
source: agentmemory
session_id: local-b41be683459808cc55cd0f695f3c11bd83ee35217d833439e0fbf98dd83c9592
importance: 8
confidence: 1
---
# Summary

A grep across recent cron output markdown files surfaced recurring Sanoid/Syncoid alerts for host pve. Offsite ZFS replication is failing because the destination syncoid.polymicro.net is unreachable and destination datasets have no snapshots, indicating a data-safety risk that needs investigation before the next backup window.

## Facts
- Sanoid/Syncoid Monitoring mail subject: "Sanoid/Syncoid Monitoring: Critical Issues" on host pve (2026-12-23 00:00 CST, iCloud IDs 370019/370020).
- Errors found in recent syncoid logs on pve.
- Destination root@syncoid.polymicro.net:data1/{data,repository,sources} not accessible.
- No snapshots found on destination datasets: tank/alpha/media, tank/alpha/sites, tank/dpool.
- Machine alert requiring no reply; flagged as data-safety issue worth checking before next backup window.
- Same pve ZFS snapshot/sync cron jobs have been mailing errors all evening.

## Concepts
- ZFS replication
- Sanoid/Syncoid
- offsite backup
- pve backup alert

## Files
- `~/.hermes/cron/output/4146a8cc1cca/2026-12-23_02-01-47.md`
- `~/.hermes/cron/output/4146a8cc1cca/2026-12-23_03-01-49.md`
- `~/.hermes/cron/output/4146a8cc1cca/2026-12-23_03-31-37.md`

_Importance: 8 · Confidence: 1_
