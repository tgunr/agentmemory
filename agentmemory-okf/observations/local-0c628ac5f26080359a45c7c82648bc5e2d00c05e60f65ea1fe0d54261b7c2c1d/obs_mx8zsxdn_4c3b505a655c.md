---
type: CommandRun
title: Verified Telegram bot token via getMe API
description: Terminal command extracted TELEGRAM_BOT_TOKEN from ~/.hermes/.env and called Telegram API
resource: agentmemory://observation/obs_mx8zsxdn_4c3b505a655c
tags: ["Telegram Bot API", "bot token verification", "environment variable loading", "commandrun"]
timestamp: 2026-12-04T13:01:32.795931+00:00
source: agentmemory
session_id: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d
importance: 3
confidence: 1
---
# Summary

A terminal command verified the Telegram bot configuration by reading TELEGRAM_BOT_TOKEN from ~/.hermes/.env and calling the getMe endpoint. The bot PMNbot (@PMNHermesbot, id 8933113586) is active and reachable, confirming the credentials are valid. The command succeeded with exit code 0 after being auto-approved under a previously saved 'always' approval rule.

## Facts
- Bot name: PMNbot
- Bot username: @PMNHermesbot
- Bot id: 8933113586
- can_read_all_group_messages: False
- API response ok: True
- Command exit code: 0
- Command duration: 650 ms
- Token sourced from ~/.hermes/.env
- Command was flagged for script execution via -c flag and auto-approved by saved 'always' approval

## Concepts
- Telegram Bot API
- bot token verification
- environment variable loading

## Files
- `~/.hermes/.env`

_Importance: 3 · Confidence: 1_
