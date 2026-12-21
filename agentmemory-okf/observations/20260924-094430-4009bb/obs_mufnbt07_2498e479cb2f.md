---
type: Error
title: Patch failed on .env: old_string mismatch due to redacted token
description: Attempted to delete TELEGRAM_BOT_TOKEN line in /Users/davec/.hermes/profiles/systems/.env
resource: agentmemory://observation/obs_mufnbt07_2498e479cb2f
tags: ["patch failure / old_string mismatch", "secret redaction breaking edits", ".env credential management", "Telegram bot configuration", "Hermes profile config", "error"]
timestamp: 2026-09-24T14:47:34.803161+00:00
source: agentmemory
session_id: 20260924_094430_4009bb
importance: 4
confidence: 1
---
# Summary

A patch to delete the TELEGRAM_BOT_TOKEN assignment from the systems profile .env failed because the old_string contained a redacted token placeholder rather than the literal secret on disk. The file does hold an active Telegram bot token at line 471 alongside TELEGRAM_ALLOWED_USERS and TELEGRAM_HOME_CHANNEL set to @tgunr, plus commented-out webhook configuration examples. To retry, the patch must match the real line or be applied via a line-based edit that does not require echoing the secret.

## Facts
- Patch target: /Users/davec/.hermes/profiles/systems/.env (replace_all=false, new_string empty = intended line deletion)
- old_string was supplied as "TELEGRAM_BOT_TOKEN=8933113586:***" — the token was masked, so it could not match the real file contents
- Error: "Could not find a match for old_string in the file"
- Actual live entry is at line 471 near sibling keys TELEGRAM_ALLOWED_USERS and TELEGRAM_HOME_CHANNEL (both set to @tgunr)
- Other matched context regions: commented template block around lines 336-340 and 344-348 (Telegram webhook docs: TELEGRAM_WEBHOOK_URL, TELEGRAM_WEBHOOK_PORT, TELEGRAM_WEBHOOK_SECRET)
- Line 470 holds a secret-like KILO_* variable value
- No file modification occurred; patch aborted safely

## Concepts
- patch failure / old_string mismatch
- secret redaction breaking edits
- .env credential management
- Telegram bot configuration
- Hermes profile config

## Files
- `/Users/davec/.hermes/profiles/systems/.env`

_Importance: 4 · Confidence: 1_
