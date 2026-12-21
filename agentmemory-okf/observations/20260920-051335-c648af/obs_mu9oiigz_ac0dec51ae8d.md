---
type: CommandRun
title: Installed pro.local crontab for Kilo usage feed
description: SSH crontab install every 5 minutes
resource: agentmemory://observation/obs_mu9oiigz_ac0dec51ae8d
tags: ["cron job scheduling", "crontab", "SSH remote command execution", "Python script automation", "kilo_usage.py", "commandrun"]
timestamp: 2026-09-20T10:34:10.302078+00:00
source: agentmemory
session_id: 20260920_051335_c648af
importance: 5
confidence: 1
---
# Summary

A remote SSH command installed a cron job on pro.local that runs the Kilo usage script every 5 minutes with output discarded. The job is agent-free (zero LLM tokens) and executes scripts/kilo_usage.py from the ~/.hermes directory. Success was confirmed by crontab -l output.

## Facts
- SSH command ran against pro.local with BatchMode and 5s ConnectTimeout
- Installed crontab entry: */5 * * * * cd ~/.hermes && python3 scripts/kilo_usage.py >/dev/null 2&>1
- Comment header: # Kilo usage feed — every 5m, no agent (zero LLM tokens)
- Script path: ~/.hermes/scripts/kilo_usage.py executed via python3
- Output confirmed: pro crontab installed; crontab -l showed the new entry
- Exit code 0, no error

## Concepts
- cron job scheduling
- crontab
- SSH remote command execution
- Python script automation
- kilo_usage.py

## Files
- `~/.hermes/scripts/kilo_usage.py`

_Importance: 5 · Confidence: 1_
