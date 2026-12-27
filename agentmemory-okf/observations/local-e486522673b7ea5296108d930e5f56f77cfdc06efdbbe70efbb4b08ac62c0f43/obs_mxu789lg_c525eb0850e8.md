---
type: CommandRun
title: Monthly backup health check found multiple failures on /home/davec
description: Ran backup-check-monthly.py via terminal; rc=0 but output shows Sanoid/Syncoid/ZFS tank problems
resource: agentmemory://observation/obs_mxu789lg_c525eb0850e8
tags: ["backup monitoring", "ZFS Sanoid/Syncoid", "pool health and dataset hierarchy", "systemd timer", "syslog alerting", "notify-send / desktop notifications", "commandrun"]
timestamp: 2026-12-19T09:12:35.476128+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 7
confidence: 1
---
# Summary

Executed the monthly backup health check on /home/davec; the script exited 0 but reported a degraded backup system with an inactive Sanoid timer, Syncoid errors, an unhealthy/full-looking Tank pool, and missing child datasets. Alerts were logged to syslog rather than shown as desktop notifications because notify-send could not start the notifications service. This indicates infrastructure issues needing investigation despite the successful exit code.

## Facts
- Command: cd /home/davec && timeout 180 python3 ~/.hermes/profiles/systems/scripts/backup-check-monthly.py; echo "rc=$?"; exit code 0, rc=0
- Sanoid status: INACTIVE; Syncoid: 1 errors/7d, 0 running, log-active-30m: N
- Tank pool: DOWN (? full); Offsite: OK (32%)
- Reported problems: sanoid.timer inactive, 1 critical syncoid errors (last 7d), tank pool NOT healthy, missing tank parents tank/dpool, tank/alpha/media, tank/alpha/sites
- Script notes cumulative CRITICAL counts would overstate issues — only last-7d counted
- notify-send unavailable: StartServiceByName for org.freedesktop.Notifications timed out; alert was written to syslog instead, with WARNING: alert failed to display

## Concepts
- backup monitoring
- ZFS Sanoid/Syncoid
- pool health and dataset hierarchy
- systemd timer
- syslog alerting
- notify-send / desktop notifications

## Files
- `~/.hermes/profiles/systems/scripts/backup-check-monthly.py`
- `/home/davec`

_Importance: 7 · Confidence: 1_
