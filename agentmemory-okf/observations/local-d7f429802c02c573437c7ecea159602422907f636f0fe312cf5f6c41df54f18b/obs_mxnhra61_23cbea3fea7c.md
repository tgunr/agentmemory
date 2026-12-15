---
type: CommandRun
title: Security scan for Telegram tokens
description: Searching ~/.hermes directory for exposed credentials
resource: agentmemory://observation/obs_mxnhra61_23cbea3fea7c
tags: ["credential scanning", "Telegram bot token", "security audit", "secret leakage", "commandrun"]
timestamp: 2026-12-14T16:32:55.609546+00:00
source: agentmemory
session_id: local-d7f429802c02c573437c7ecea159602422907f636f0fe312cf5f6c41df54f18b
importance: 7
confidence: 1
---
# Summary

A shell command was executed to audit files in the ~/.hermes directory for leaked Telegram bot tokens. Multiple backup .env files were found to contain sensitive credential patterns.

## Facts
- .env.bak-20261125T155850Z contains 2 matches
- .env.bak-20260930T103115Z contains 1 match
- .env.bak-20261023T122922Z contains 1 match
- Scan targeted patterns: [0-9]{8,10}:AA[A-Za-z0-9_-]{30,} and TELEGRAM_BOT_TOKEN

## Concepts
- credential scanning
- Telegram bot token
- security audit
- secret leakage

## Files
- `~/.hermes/pastes/paste_1_115935.txt`
- `~/.hermes/.env.bak-20261125T155850Z`
- `~/.hermes/.env.bak-20260930T103115Z`
- `~/.hermes/.env.bak-20261023T122922Z`
- `~/.hermes/config.yaml`
- `~/.hermes/auth.json`
- `~/.hermes/channel_directory.json`
- `~/.hermes/bot_relay/roster.json`

_Importance: 7 · Confidence: 1_
