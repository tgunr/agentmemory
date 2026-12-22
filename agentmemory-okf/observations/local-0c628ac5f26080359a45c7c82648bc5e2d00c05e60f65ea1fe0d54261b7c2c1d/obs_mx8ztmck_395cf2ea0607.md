---
type: CommandRun
title: Checked Telegram bot webhook status via API
description: Ran terminal command to query getWebhookInfo using token from ~/.hermes/.env
resource: agentmemory://observation/obs_mx8ztmck_395cf2ea0607
tags: ["Telegram Bot API", "webhook polling mode", "environment variable extraction", "shell script execution", "commandrun"]
timestamp: 2026-12-04T13:02:05.156097+00:00
source: agentmemory
session_id: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d
importance: 4
confidence: 1
---
# Summary

A terminal command checked the Telegram bot's webhook/polling mode by reading the bot token from ~/.hermes/.env and querying the getWebhookInfo endpoint. The result shows no webhook is configured, there are no pending updates, and no errors, indicating the bot is likely operating in polling mode. The command executed successfully after being auto-approved due to a prior user approval setting.

## Facts
- Extracted TELEGRAM_BOT_TOKEN from ~/.hermes/.env using grep and cut
- Called Telegram API getWebhookInfo with 15-second max timeout
- Result: webhook url set: False, pending_update_count: 0, last_error: None
- Command exited with code 0 and no error message
- Command was flagged for script execution via -c flag and auto-approved by a saved 'always' approval

## Concepts
- Telegram Bot API
- webhook polling mode
- environment variable extraction
- shell script execution

## Files
- `~/.hermes/.env`

_Importance: 4 · Confidence: 1_
