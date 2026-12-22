---
type: CommandRun
title: Installed kilo usage cron job on pve.local
description: SSH remote crontab update for automated usage reporting
resource: agentmemory://observation/obs_mu9oipbh_0046a188f456
tags: ["cron job scheduling", "SSH remote administration", "crontab management", "commandrun"]
timestamp: 2026-09-20T10:34:19.177448+00:00
source: agentmemory
session_id: 20260920_051335_c648af
importance: 5
confidence: 1
---
# Summary

An SSH command was executed against pve.local to install a user crontab that runs scripts/kilo_usage.py from ~/.hermes every 5 minutes. The new job was added alongside an existing sync-startup.sh cron entry without removing it. This configures automated Kilo usage reporting every five minutes with no agent and zero LLM token consumption.

## Facts
- SSH connected to pve.local with BatchMode=yes and ConnectTimeout=5
- Installed crontab entry: */5 * * * * cd ~/.hermes && python3 scripts/kilo_usage.py >/dev/null 2&>1
- Existing crontab retained: */5 * * * * /home/davec/.startup/scripts/sync-startup.sh
- Command exit code 0, output confirms "pve crontab installed"

## Concepts
- cron job scheduling
- SSH remote administration
- crontab management

## Files
- `~/.hermes/scripts/kilo_usage.py`
- `/home/davec/.startup/scripts/sync-startup.sh`

_Importance: 5 · Confidence: 1_
