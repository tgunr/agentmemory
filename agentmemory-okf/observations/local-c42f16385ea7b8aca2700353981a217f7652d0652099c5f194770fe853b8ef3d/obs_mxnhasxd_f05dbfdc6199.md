---
type: CommandRun
title: Search Telegram environment variables
description: Inspecting .env files across Hermes profiles
resource: agentmemory://observation/obs_mxnhasxd_f05dbfdc6199
tags: ["environment variables", ".env files", "Telegram Bot API", "profile configuration", "commandrun"]
timestamp: 2026-12-14T16:20:06.769298+00:00
source: agentmemory
session_id: local-c42f16385ea7b8aca2700353981a217f7652d0652099c5f194770fe853b8ef3d
importance: 3
confidence: 1
---
# Summary

The user ran a shell command to audit Telegram-related environment variables across multiple Hermes profile configurations. This helps identify configuration patterns or discrepancies between different system profiles.

## Facts
- Searched ~/.hermes/.env and three profile-specific .env files: cc, designer, and systems.
- Identified TELEGRAM_BOT_TOKEN, TELEGRAM_ALLOWED_USERS, and TELEGRAM_HOME_CHANNEL in all files.
- The 'cc' and 'designer' profiles share identical Telegram configuration values.
- The 'systems' profile uses a different format for TELEGRAM_ALLOWED_USERS (starting with @tgu).

## Concepts
- environment variables
- .env files
- Telegram Bot API
- profile configuration

## Files
- `~/.hermes/.env`
- `~/.hermes/profiles/cc/.env`
- `~/.hermes/profiles/designer/.env`
- `~/.hermes/profiles/systems/.env`

_Importance: 3 · Confidence: 1_
