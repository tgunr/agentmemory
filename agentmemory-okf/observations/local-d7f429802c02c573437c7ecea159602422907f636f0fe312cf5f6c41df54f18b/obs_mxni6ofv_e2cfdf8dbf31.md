---
type: CommandRun
title: Inspect environment and gateway configuration
description: Checking .env and Telegram gateway env variable mappings
resource: agentmemory://observation/obs_mxni6ofv_e2cfdf8dbf31
tags: ["environment variables", "credential management", "platform gateway", "env overrides", "commandrun"]
timestamp: 2026-12-14T16:44:53.947703+00:00
source: agentmemory
session_id: local-d7f429802c02c573437c7ecea159602422907f636f0fe312cf5f6c41df54f18b
importance: 4
confidence: 1
---
# Summary

The command inspected the .env file and the Telegram platform gateway configuration. This was done to verify environment variable names and how credentials like WARDEN_BOT_TOKEN and TELEGRAM_BOT_TOKEN are managed.

## Facts
- JEV_BASE_URL is set to https://jevmodel.org/v1/systemone
- WARDEN_DB is set to warden.db
- Telegram gateway uses EnvCred for TELEGRAM_BOT_TOKEN overrides
- Telegram environment variables include TELEGRAM_ALLOWED_USERS, TELEGRAM_ALLOW_ALL_USERS, and TELEGRAM_GROUP_ALLOWED_CHATS

## Concepts
- environment variables
- credential management
- platform gateway
- env overrides

## Files
- `~/.hermes/.env`
- `~/.hermes/hermes-agent/plugins/platforms/telegram/gateway_env.py`

_Importance: 4 · Confidence: 1_
