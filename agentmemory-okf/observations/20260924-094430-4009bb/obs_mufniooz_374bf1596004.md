---
type: CommandRun
title: TELEGRAM_BOT_TOKEN found in multiple Hermes profile .env files
description: Read-only search of ~/.hermes/profiles for Telegram bot token configuration
resource: agentmemory://observation/obs_mufniooz_374bf1596004
tags: ["Telegram bot token", "Hermes profiles", ".env environment configuration", "environment variable search", "secret redaction", "commandrun"]
timestamp: 2026-09-24T14:52:55.808131+00:00
source: agentmemory
session_id: 20260924_094430_4009bb
importance: 5
confidence: 1
---
# Summary

A read-only terminal search checked Hermes profile .env files for a Telegram bot token and found the variable duplicated across several profiles and an Ollama snapshot. The output only showed masked values, so the actual credential was not exposed. This suggests shared or replicated Telegram bot configuration across profiles.

## Facts
- Command used find to list .env files under /Users/davec/.hermes/profiles and rg to search for a line starting with TELEGRAM_BOT_TOKEN=.
- Matches were found at line 471 in /Users/davec/.hermes/profiles/shop/.env, /Users/davec/.hermes/profiles/cc/.env, /Users/davec/.hermes/profiles/ollama/state-snapshots/20260615-094159-pre-update/.env, and /Users/davec/.hermes/profiles/ollama/.env.
- A match was also found at line 474 in /Users/davec/.hermes/profiles/ai/.env.
- personal/.env, ranch/.env, and systems/.env were checked but had no TELEGRAM_BOT_TOKEN line in the output.
- Command exited 0 with no error; token values were masked in the output.

## Concepts
- Telegram bot token
- Hermes profiles
- .env environment configuration
- environment variable search
- secret redaction

## Files
- `/Users/davec/.hermes/profiles/shop/.env`
- `/Users/davec/.hermes/profiles/cc/.env`
- `/Users/davec/.hermes/profiles/ollama/state-snapshots/20260615-094159-pre-update/.env`
- `/Users/davec/.hermes/profiles/ollama/.env`
- `/Users/davec/.hermes/profiles/ai/.env`

_Importance: 5 · Confidence: 1_
