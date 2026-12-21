---
type: Error
title: Skill creation failed: description exceeds 60-char limit
description: skill_manage create for hermes-gateway-platforms (category: configuration)
resource: agentmemory://observation/obs_mtblkqzx_4ad5057a3411
tags: ["skill creation", "Hermes gateway platform removal", "configuration management", "error"]
timestamp: 2026-08-27T14:07:45.833737+00:00
source: agentmemory
session_id: 20260827_084720_f2ff44
importance: 5
confidence: 1
---
# Summary

A post_tool_call observation of skill_manage create for the skill "hermes-gateway-platforms" (category: configuration) returned an error because the 84-character description exceeded the 60-character system-prompt budget. The skill documents the full procedure to remove Hermes gateway platforms (BlueBubbles/iMessage, Telegram, Email), emphasizing that config.yaml's enabled: false is not enough when .env holds credentials—both must be cleared and the gateway restarted via launchctl to silence the reconnection watcher.

## Facts
- Skill name: hermes-gateway-platforms
- Category: configuration
- Error: Description is 84 chars; new skills must fit 60-char system-prompt budget (one sentence, trigger first, ends with a period)
- Skill index truncates longer descriptions to 57 chars + '...', destroying routing signal; detail must move into the skill body
- Skill content covers removing/disabling Hermes gateway platforms: BlueBubbles/iMessage, Telegram, Email
- Platform state sourced from ~/.hermes/config.yaml (platforms.<platform>.enabled) AND ~/.hermes/.env credentials
- enabled: false is insufficient if .env has credentials; adapter spawns reconnection watcher logging 'Reconnecting <platform>' every 60-300s
- Full removal requires stripping <PLATFORM>_* env vars from all .env files, removing config blocks, deleting pending messages, and restarting via launchctl kickstart -k gui/$(id -u)/ai.hermes.gateway

## Concepts
- skill creation
- Hermes gateway platform removal
- configuration management

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/.env`
- `~/.hermes/profiles/*/.env`
- `~/.hermes/profiles/*/config.yaml`
- `~/.hermes/pending_messages/pending-*.json`
- `~/.hermes/logs/gateway.log`
- `scripts/strip_platform_env.py`

_Importance: 5 · Confidence: 1_
