---
type: Error
title: Skill creation failed: description exceeds 60-char limit
description: skill_manage create action for hermes-gateway-platforms
resource: agentmemory://observation/obs_mtbll1hq_f9d897f99f78
tags: ["skill management", "Hermes gateway platform removal", ".env configuration overriding config.yaml", "launchd restart", "BlueBubbles", "Telegram", "error"]
timestamp: 2026-08-27T14:07:59.435704+00:00
source: agentmemory
session_id: 20260827_084720_f2ff44
importance: 5
confidence: 1
---
# Summary

A skill_manage create call attempted to register the 'hermes-gateway-platforms' configuration skill but was rejected because its 64-character description violated the 60-character budget. The operational detail (env var stripping, config unset, launchd restart, verification grep) must be moved into the skill body, with a short trigger-first description meeting the constraint.

## Facts
- Skill creation returned success=false; error states description is 64 chars, exceeding the 60-char system-prompt budget.
- New skill descriptions must be one sentence, trigger-first, and end with a period; longer descriptions are truncated to 57 chars + '...' in the skill index, destroying routing signal.
- The failed skill content documents removing/disabling Hermes gateway platforms (BlueBubbles, Telegram, Email).
- Critical gotcha: enabled: false in config.yaml is insufficient if .env holds credentials; the adapter prefers .env and spawns a reconnection watcher logging 'Reconnecting <platform>' every 60-300s.
- Full removal requires stripping <PLATFORM>_* vars from ~/.hermes/.env and ~/.hermes/profiles/*/.env via python3 scripts/strip_platform_env.py <platform>, removing the config block, deleting pending message files, and restarting the gateway.
- Gateway restart: launchctl kickstart -k gui/$(id -u)/ai.hermes.gateway (launchd KeepAlive=true; no unload needed).

## Concepts
- skill management
- Hermes gateway platform removal
- .env configuration overriding config.yaml
- launchd restart
- BlueBubbles
- Telegram

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/.env`
- `~/.hermes/profiles/*/.env`
- `~/.hermes/profiles/*/config.yaml`
- `scripts/strip_platform_env.py`
- `~/.hermes/logs/gateway.log`

_Importance: 5 · Confidence: 1_
