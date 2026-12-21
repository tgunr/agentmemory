---
type: CommandRun
title: backup-check-monthly.py reports critical ZFS/syncoid issues
description: Ran monthly backup health check script plus mailbox size check
resource: agentmemory://observation/obs_mtoj1kpj_86ccc3de26c3
tags: ["ZFS replication monitoring", "Sanoid", "Syncoid", "backup health check", "sendmail fallback", "commandrun"]
timestamp: 2026-09-05T15:17:52.257891+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 6
confidence: 1
---
# Summary

Executed backup-check-monthly.py which monitors ZFS replication health via Sanoid and Syncoid. The script detected critical issues including over a million syncoid errors in 7 days, a potentially hung syncoid process, and an offsite pool at 96% capacity that is unreachable. Email notification initially failed but was delivered via sendmail fallback; the user's local mailbox was also checked.

## Facts
- Sanoid: ACTIVE
- Syncoid: 1,462,158 errors in last 7 days, 1 instance running, no log activity in 30 minutes (possibly hung)
- Tank pool: ONLINE at 52% full
- Offsite: FULL/UNREACHABLE at 96% full
- Problems flagged: critical syncoid errors (last 7d), hung syncoid process, offsite data1 at 96% capacity
- First email send attempt failed (rc=1); fallback via sendmail succeeded to davec@polymicro.net
- /var/mail/davec mailbox is 14,496,648 bytes, last modified Sep 5 10:15

## Concepts
- ZFS replication monitoring
- Sanoid
- Syncoid
- backup health check
- sendmail fallback

## Files
- `/Users/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py`
- `/var/mail/davec`

_Importance: 6 · Confidence: 1_
