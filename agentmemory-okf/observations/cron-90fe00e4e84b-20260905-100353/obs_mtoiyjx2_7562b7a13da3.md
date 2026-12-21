---
type: CommandRun
title: Monthly backup health check script executed
description: Ran backup-check-monthly.py from Hermes systems scripts directory
resource: agentmemory://observation/obs_mtoiyjx2_7562b7a13da3
tags: ["backup monitoring", "Sanoid/Syncoid ZFS replication", "ZFS pool health", "sendmail fallback", "commandrun"]
timestamp: 2026-09-05T15:15:31.279643+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 5
confidence: 1
---
# Summary

The monthly backup check script completed successfully (exit code 0). It reported Sanoid active, Syncoid with no errors in 7 days but one hung process, the Tank ZFS pool online at 52% capacity, and the offsite backup unreachable at 96% full. Two problems were flagged: a potentially stuck syncoid process and the offsite drive being nearly full. The initial email notification failed but succeeded via sendmail fallback.

## Facts
- Command: cd /Users/davec/.hermes/profiles/systems/scripts && python3 backup-check-monthly.py 2>&1
- Exit code: 0
- Sanoid status: ACTIVE
- Syncoid: 0 errors over 7 days, 1 running, log-active-30m: N
- Tank pool: ONLINE, 52% full
- Offsite: FULL/UNREACHABLE at 96% full
- Problems detected: syncoid running with no log activity in 30 minutes (possibly hung), offsite data1 at 96% full
- Primary email send failed (rc=1), fell back to sendmail
- Email sent via sendmail to davec@polymicro.net

## Concepts
- backup monitoring
- Sanoid/Syncoid ZFS replication
- ZFS pool health
- sendmail fallback

## Files
- `/Users/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py`

_Importance: 5 · Confidence: 1_
