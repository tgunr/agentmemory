---
type: file_edit
title: Enrich backup-check failure email with tank, autosnap, and offsite details
description: Patch to backup-check-monthly.py improves diagnostic body sent via himalaya
resource: agentmemory://observation/obs_mtoivdcs_000cf8a70b16
tags: ["backup monitoring", "email notification formatting", "ZFS tank pool", "Sanoid autosnapshots", "rsync.net offsite backup", "syncoid logs", "himalaya email CLI", "file_edit"]
timestamp: 2026-09-05T15:13:02.808391+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 4
confidence: 1
---
# Summary

Patched the monthly backup check script so failure notification emails include more diagnostic context: tank pool details, the five most recent Sanoid autosnapshots, and rsync_net offsite details, in addition to the existing problem list and syncoid log pointer. This makes troubleshooting backup failures possible directly from the email without SSHing in.

## Facts
- File edited: /Users/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py
- Failure email body now built incrementally instead of one f-string
- Added tank pool details: report['tank'].get('details') joined with "; "
- Added last autosnaps list (first 5) from report["sanoid"]["last_autosnap"] on failure path
- Added offsite detail section from report["rsync_net"].get("details")
- Retained instruction to check /var/log/syncoid/*.log for details
- Email sent via himalaya using send_email(subject, body)
- Lint status: ok

## Concepts
- backup monitoring
- email notification formatting
- ZFS tank pool
- Sanoid autosnapshots
- rsync.net offsite backup
- syncoid logs
- himalaya email CLI

## Files
- `/Users/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py`

_Importance: 4 · Confidence: 1_
