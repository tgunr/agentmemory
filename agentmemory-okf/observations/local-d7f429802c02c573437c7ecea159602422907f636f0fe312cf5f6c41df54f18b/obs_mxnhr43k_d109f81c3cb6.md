---
type: CommandRun
title: Search Telegram configuration in .env
description: Grep for Telegram-related environment variables
resource: agentmemory://observation/obs_mxnhr43k_d109f81c3cb6
tags: ["environment variables", "Telegram integration", "webhook mode", "long polling", "hermes configuration", "commandrun"]
timestamp: 2026-12-14T16:32:47.744898+00:00
source: agentmemory
session_id: local-d7f429802c02c573437c7ecea159602422907f636f0fe312cf5f6c41df54f18b
importance: 3
confidence: 1
---
# Summary

The user executed a grep command to inspect Telegram integration settings within the Hermes environment configuration. This reveals the structure of the Telegram integration, including support for webhook and long polling modes.

## Facts
- Environment variables found in ~/.hermes/.env
- TELEGRAM_BOT_TOKEN, TELEGRAM_ALLOWED_USERS, TELEGRAM_HOME_CHANNEL, and TELEGRAM_HOME_CHANNEL_NAME are configured
- Telegram integration supports both long polling and webhook modes via TELEGRAM_WEBHOOK_URL
- Webhook port is set to 8443

## Concepts
- environment variables
- Telegram integration
- webhook mode
- long polling
- hermes configuration

## Files
- `~/.hermes/.env`

_Importance: 3 · Confidence: 1_
