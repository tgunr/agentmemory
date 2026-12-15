---
type: CommandRun
title: Search for Telegram Bot Tokens in Hermes profiles
description: Scanning .env files across multiple user profiles
resource: agentmemory://observation/obs_mufnj6x6_41df1e202cf1
tags: ["environment variables", ".env files", "credential reuse", "Telegram Bot API", "commandrun"]
timestamp: 2026-09-24T14:53:19.432280+00:00
source: agentmemory
session_id: 20260924_094430_4009bb
importance: 5
confidence: 1
---
# Summary

A shell command was executed to find the TELEGRAM_BOT_TOKEN in various .env files within the Hermes profiles directory. The search revealed that several distinct profiles share the exact same Telegram bot token, suggesting shared credentials across environments.

## Facts
- The same TELEGRAM_BOT_TOKEN (8933113586:***) is reused across multiple profiles: ai, cc, ollama, ranch, shop, and the ollama pre-update snapshot.
- Profiles 'develop', 'personal', and 'systems' do not have the TELEGRAM_BOT_TOKEN defined in their .env files.
- The token is located around line 471 or 474 in the identified files.

## Concepts
- environment variables
- .env files
- credential reuse
- Telegram Bot API

## Files
- `/Users/davec/.hermes/profiles/ai/.env`
- `/Users/davec/.hermes/profiles/cc/.env`
- `/Users/davec/.hermes/profiles/develop/.env`
- `/Users/davec/.hermes/profiles/ollama/.env`
- `/Users/davec/.hermes/profiles/personal/.env`
- `/Users/davec/.hermes/profiles/ranch/.env`
- `/Users/davec/.hermes/profiles/shop/.env`
- `/Users/davec/.hermes/profiles/systems/.env`
- `/Users/davec/.hermes/profiles/ollama/state-snapshots/20260615-094159-pre-update/.env`

_Importance: 5 · Confidence: 1_
