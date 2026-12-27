---
type: CommandRun
title: Checked cron registration for local scripts and systems profile jobs
description: Ran terminal command on /home/davec to audit script cron status and list systems profile scripts
resource: agentmemory://observation/obs_mxu741j7_7ce486cf0b27
tags: ["cron job registration", "systems profile cron", "backup health check", "script audit", "commandrun"]
timestamp: 2026-12-19T09:09:18.403390+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 5
confidence: 1
---
# Summary

A terminal command audited whether nine local scripts are registered in the user's personal cron jobs, finding only unfinished_session_audit.py present. It then inspected the systems profile cron configuration, revealing a single monthly backup health-check job, and listed the systems profile scripts directory containing the backup script and an SDR long-test watch script.

## Facts
- 8 of 9 checked scripts are not in ~/.hermes/cron/jobs.json: guish.sh, swap-llamacpp-model.sh, mini-suspend.sh, mini-restore.sh, webui-watchdog.sh, webui-launch.py, deck_reminders_sync.py, git-auto-commit.py
- unfinished_session_audit.py is registered in cron
- Systems profile cron (at ~/.hermes/profiles/systems/cron/jobs.json) contains one job: id 90fe00e4e84b, name backup-system-monthly-check, script backup-check-monthly.py
- Backup job description: verify sanoid timer active, syncoid not hung, tank pool OK, rsync.net space healthy; sends macOS sticky alert and email to davec@polymicro.net
- Systems profile scripts directory (~/.hermes/profiles/systems/scripts/) contains backup-check-monthly.py, sdr_longtest_watch.sh, __pycache__, .sdr_longtest_done
- Command was flagged for script execution via -c flag and auto-approved by saved 'always' approval

## Concepts
- cron job registration
- systems profile cron
- backup health check
- script audit

## Files
- `/home/davec/.hermes/cron/jobs.json`
- `/home/davec/.hermes/profiles/systems/cron/jobs.json`
- `/home/davec/.hermes/profiles/systems/scripts/`

_Importance: 5 · Confidence: 1_
