---
type: CommandRun
title: Remove TELEGRAM_BOT_TOKEN from develop .env
description: sed in-place deletion of token line from ~/.hermes/profiles/develop/.env
resource: agentmemory://observation/obs_mu9jkd2l_e1233dda706f
tags: ["environment variable management", "secret removal", "sed in-place editing", ".env configuration", "commandrun"]
timestamp: 2026-09-20T08:15:38.536543+00:00
source: agentmemory
session_id: 20260920_030430_a1574b
importance: 5
confidence: 1
---
# Summary

A sed command removed the TELEGRAM_BOT_TOKEN line from the develop profile environment file. The operation completed successfully (exit code 0) and left a .bak backup of the original file. This removes a sensitive credential reference from the environment configuration.

## Facts
- Command: sed -i.bak '/^TELEGRAM_BOT_TOKEN=/d' ~/.hermes/profiles/develop/.env
- Backup file created with .bak suffix
- Exit code: 0, no errors
- TELEGRAM_BOT_TOKEN line deleted from ~/.hermes/profiles/develop/.env

## Concepts
- environment variable management
- secret removal
- sed in-place editing
- .env configuration

## Files
- `~/.hermes/profiles/develop/.env`

_Importance: 5 · Confidence: 1_
