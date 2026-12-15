---
type: CommandRun
title: Remove Telegram configuration from .env files
description: Security cleanup of environment variables
resource: agentmemory://observation/obs_mxnhaw7o_4419f5fbb94c
tags: ["environment variable sanitization", "regex pattern matching", ".env file management", "commandrun"]
timestamp: 2026-12-14T16:20:11.028702+00:00
source: agentmemory
session_id: local-c42f16385ea7b8aca2700353981a217f7652d0652099c5f194770fe853b8ef3d
importance: 6
confidence: 1
---
# Summary

A Python script was executed to scrub Telegram-related credentials and configuration from multiple .env files in the .hermes directory. This was done to sanitize the environment, with automatic backups created for each modified file.

## Facts
- Targeted files: /Users/davec/.hermes/.env and profile-specific .env files
- Removed variables: TELEGRAM_BOT_TOKEN, TELEGRAM_ALLOWED_USERS, TELEGRAM_HOME_CHANNEL, TELEGRAM_HOME_CHANNEL_NAME
- Backup files were created using the format .env.bak-telegram-YYYYMMDD-HHMMSS
- Total removals: 3 from root, 3 from cc, 3 from designer, 2 from systems

## Concepts
- environment variable sanitization
- regex pattern matching
- .env file management

## Files
- `/Users/davec/.hermes/.env`
- `/Users/davec/.hermes/profiles/cc/.env`
- `/Users/davec/.hermes/profiles/designer/.env`
- `/Users/davec/.hermes/profiles/systems/.env`

_Importance: 6 · Confidence: 1_
