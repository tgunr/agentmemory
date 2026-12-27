---
type: CommandRun
title: Monthly backup check ran with offsite unreachable
description: Backup health check executed from the systems scripts directory
resource: agentmemory://observation/obs_mtoiktoi_6ae871cec46d
tags: ["backup health monitoring", "Sanoid and Syncoid ZFS snapshot synchronization", "offsite backup reachability", "rsync.net unreachable", "email notification fallback", "sendmail delivery", "commandrun"]
timestamp: 2026-09-05T15:04:50.746736+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 4
confidence: 1
---
# Summary

A monthly backup health check completed successfully with exit code 0, showing local snapshot and tank health normal. The offsite target was unreachable due to rsync.net being down, so the notification had to fall back from email to sendmail.

## Facts
- Command ran as python3 backup-check-monthly.py from /Users/davec/.hermes/profiles/systems/scripts and exited with code 0.
- Report timestamp was 2026-09-05 10:04.
- Sanoid was ACTIVE, Syncoid reported 0 errors with 1 running, and Tank status was OK.
- Offsite status was FULL/UNREACHABLE with N/A%, and the reported problem was rsync.net unreachable.
- Primary email send failed with rc=1, but fallback email delivery succeeded via sendmail to the configured recipient.

## Concepts
- backup health monitoring
- Sanoid and Syncoid ZFS snapshot synchronization
- offsite backup reachability
- rsync.net unreachable
- email notification fallback
- sendmail delivery

## Files
- `/Users/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py`

_Importance: 4 · Confidence: 1_
