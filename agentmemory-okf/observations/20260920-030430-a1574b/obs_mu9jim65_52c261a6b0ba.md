---
type: CommandRun
title: Telegram bot token found in Hermes profile env files
description: Grep across ~/.hermes/profiles for Telegram bot token variable names
resource: agentmemory://observation/obs_mu9jim65_52c261a6b0ba
tags: ["Telegram bot token", "Telegram 机器人令牌", "environment configuration", "Hermes profiles", "credential storage", "skill index cache", "commandrun"]
timestamp: 2026-09-20T08:14:17.013766+00:00
source: agentmemory
session_id: 20260920_030430_a1574b
importance: 6
confidence: 1
---
# Summary

A search for Telegram bot token variables across Hermes profiles found commented placeholders and configured masked values in both the personal and develop profiles. A cached ClawHub skill index also matched, likely because token names appear in skill metadata. This shows credentials are stored in profile .env files and should be handled carefully when inspecting configuration.

## Facts
- Command ran grep -Rni for HERMES_TELEGRAM_BOT_TOKEN, TELEGRAM_BOT_TOKEN, and telegram_bot_token under ~/.hermes/profiles.
- Both ~/.hermes/profiles/personal/.1.env and ~/.hermes/profiles/develop/.env contain a commented placeholder # TELEGRAM_BOT_TOKEN= at line 338.
- Both files contain a configured TELEGRAM_BOT_TOKEN= entry at line 471; the output value was masked as 8933113586:*** by the tool result.
- Line 1 of ~/.hermes/profiles/develop/skills/.hub/index-cache/clawhub_catalog_v1.json also matched, indicating the token variable name appears in cached skill/catalog metadata.
- The output was truncated after a large JSON blob of ClawHub skill descriptions, so only the first matching lines and catalog excerpts were visible.

## Concepts
- Telegram bot token
- Telegram 机器人令牌
- environment configuration
- Hermes profiles
- credential storage
- skill index cache

## Files
- `/Users/davec/.hermes/profiles/personal/.1.env`
- `/Users/davec/.hermes/profiles/develop/.env`
- `/Users/davec/.hermes/profiles/develop/skills/.hub/index-cache/clawhub_catalog_v1.json`

_Importance: 6 · Confidence: 1_
