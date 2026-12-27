---
type: CommandRun
title: Hermes cron create help retrieved via SSH, config.yaml has YAML error
description: SSH to pve.local, hermes agent at /home/davec/.hermes
resource: agentmemory://observation/obs_mu9oho1c_edb0daceab89
tags: ["Hermes cron job scheduling", "YAML configuration validation", "SSH remote command execution", "hermes config edit", "commandrun"]
timestamp: 2026-09-20T10:33:30.858713+00:00
source: agentmemory
session_id: 20260920_051335_c648af
importance: 5
confidence: 1
---
# Summary

An SSH command to pve.local retrieved the help text for `hermes cron create`, revealing scheduling and delivery options for Hermes cron jobs. The output also surfaced a YAML formatting error at line 936 of /home/davec/.hermes/config.yaml, preventing recent settings from being applied. Hermes remains on its last good configuration until the config is fixed with `hermes config edit` and validated with `hermes config check`.

## Facts
- SSH command executed against pve.local with 5s connect timeout and BatchMode=yes
- Hermes settings file /home/davec/.hermes/config.yaml has formatting error at line 936: "mapping values are not allowed in this context"
- Hermes is running on last good settings; recent config changes not applied until line 936 is fixed
- hermes cron create syntax: hermes cron create [options] schedule [prompt]
- Options include --name, --deliver, --failure-deliver, --repeat, --skill, --script, --no-agent, --monitor-script, --monitor-url, --workdir, --model, --provider, --reasoning-effort, --continuity, --paused, --paused-reason
- --deliver targets: origin, local, telegram, discord, signal, platform:chat_id, bot-chat[:profile]
- --no-agent runs script on schedule without LLM, delivering stdout directly (watchdog pattern)

## Concepts
- Hermes cron job scheduling
- YAML configuration validation
- SSH remote command execution
- hermes config edit

## Files
- `/home/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
