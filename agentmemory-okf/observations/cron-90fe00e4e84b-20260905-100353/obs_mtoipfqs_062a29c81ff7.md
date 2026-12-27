---
type: CommandRun
title: Inspect hermes cron edit options and list scheduled jobs
description: Checked available edit flags and current cron job state
resource: agentmemory://observation/obs_mtoipfqs_062a29c81ff7
tags: ["hermes cron", "scheduled jobs", "delivery failure", "gateway service", "commandrun"]
timestamp: 2026-09-05T15:08:25.958330+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 4
confidence: 1
---
# Summary

Inspected the hermes cron edit CLI help and listed scheduled jobs. There is one active monthly backup check job whose last delivery failed due to a Telegram chat not found, and the gateway is currently stopped so jobs won't fire automatically.

## Facts
- hermes cron edit supports --schedule, --prompt, --name, --deliver, --failure-deliver, --repeat, --skill/--add-skill/--remove-skill/--clear-skills, --script, --no-agent/--agent, --continuity/--no-continuity, --monitor-script, --monitor-url, --workdir, --model, --provider, --reasoning-effort
- One active job: 90fe00e4e84b named backup-system-monthly-check
- Schedule: 0 10 15 * * * (15th of month at 10:00), Repeat ∞
- Next run: 2026-09-15T10:00:00-05:00
- Deliver: all; Script: python3 /Users/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py
- Last run: 2026-07-17T12:49:51.838387-05:00 ok; currently running execution ced79fb858664f2d9d555c687dcfe61c
- Delivery failed: Telegram send failed: Chat not found
- Gateway is not running — jobs won't fire automatically; start with hermes gateway install

## Concepts
- hermes cron
- scheduled jobs
- delivery failure
- gateway service

## Files
- `/Users/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py`

_Importance: 4 · Confidence: 1_
