---
type: CommandRun
title: Inspect .env for Telegram bot integration settings
description: rg/wc on /Users/davec/.hermes/profiles/systems/.env
resource: agentmemory://observation/obs_mufnbnnu_1befb75ad873
tags: ["Telegram bot integration", "environment variables", "long polling vs webhook mode", "cron delivery channel", "secret redaction", "commandrun"]
timestamp: 2026-09-24T14:47:27.876795+00:00
source: agentmemory
session_id: 20260924_094430_4009bb
importance: 3
confidence: 1
---
# Summary

Verified Telegram integration is live-configured in the systems profile .env: bot token active, allowed users and home channel both set to @tgunr. Slack bot token remains commented out. Webhook mode is not enabled (only long-poll defaults documented).

## Facts
- File has 485 lines.
- Line 471: TELEGRAM_BOT_TOKEN is set to a live bot token (value redacted; prefix 8933113586).
- Line 472: TELEGRAM_ALLOWED_USERS=@tgunr (comma-separated user IDs).
- Line 473: TELEGRAM_HOME_CHANNEL=@tgunr (default chat for cron delivery).
- Line 326: SLACK_BOT_TOKEN is commented out; no Slack bot token configured.
- Lines 335-347 contain documented (commented) examples: TELEGRAM_BOT_TOKEN, TELEGRAM_ALLOWED_USERS, TELEGRAM_HOME_CHANNEL, TELEGRAM_HOME_CHANNEL_NAME, plus webhook mode options TELEGRAM_WEBHOOK_URL (example https://my-app.fly.dev/telegram), TELEGRAM_WEBHOOK_PORT=8443, TELEGRAM_WEBHOOK_SECRET (recommended for production).
- Default Telegram transport is long polling; setting TELEGRAM_WEBHOOK_URL switches to webhook mode.
- Command exited 0 with rg combined using || true.

## Concepts
- Telegram bot integration
- environment variables
- long polling vs webhook mode
- cron delivery channel
- secret redaction

## Files
- `/Users/davec/.hermes/profiles/systems/.env`

_Importance: 3 · Confidence: 1_
