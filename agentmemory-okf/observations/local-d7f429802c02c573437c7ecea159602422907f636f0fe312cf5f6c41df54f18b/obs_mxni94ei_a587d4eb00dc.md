---
type: conversation
title: Decision to remove Warden bot configuration
description: Clarification on environment variables in ~/.hermes/.env
resource: agentmemory://observation/obs_mxni94ei_a587d4eb00dc
tags: ["environment variables", "Telegram bot configuration", "dotenv", "conversation"]
timestamp: 2026-12-14T16:46:47.946333+00:00
source: agentmemory
session_id: local-d7f429802c02c573437c7ecea159602422907f636f0fe312cf5f6c41df54f18b
importance: 5
confidence: 1
---
# Summary

The agent identified redundant or separate bot configurations in the Hermes environment file. After clarifying with the user, the decision was made to remove all Warden-related tokens and database lines.

## Facts
- Two Telegram bot tokens were identified in ~/.hermes/.env: TELEGRAM_BOT_TOKEN and WARDEN_BOT_TOKEN.
- Warden configuration includes WARDEN_BOT_TOKEN (line 513) and WARDEN_DB entries.
- User confirmed that Warden should be stripped entirely from the environment configuration.

## Concepts
- environment variables
- Telegram bot configuration
- dotenv

## Files
- `~/.hermes/.env`

_Importance: 5 · Confidence: 1_
