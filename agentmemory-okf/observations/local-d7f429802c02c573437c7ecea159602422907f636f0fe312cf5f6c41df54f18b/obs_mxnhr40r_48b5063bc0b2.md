---
type: Search
title: Search for sensitive credentials in ~/.hermes
description: Scanning for Telegram bot tokens and secret key patterns
resource: agentmemory://observation/obs_mxnhr40r_48b5063bc0b2
tags: ["credential scanning", "secret management", "telegram bot token", "security audit", "search"]
timestamp: 2026-12-14T16:32:47.643676+00:00
source: agentmemory
session_id: local-d7f429802c02c573437c7ecea159602422907f636f0fe312cf5f6c41df54f18b
importance: 7
confidence: 1
---
# Summary

The agent performed a recursive grep search within the ~/.hermes directory to identify files containing sensitive credentials like Telegram bot tokens. This was done to audit the security of the environment and locate where secrets are stored or potentially exposed.

## Facts
- Searched for patterns matching 'TELEGRAM_BOT_TOKEN' and specific hex/ID formats.
- Identified multiple potential leak locations including .env backups and plugin configurations.
- Found hits in telegram-related plugins: telegram_managed_bot.py, standalone.py, adapter.py, and gateway_env.py.
- Found hits in configuration files: config.py, config_defaults.py, and config-secret-keys.json.

## Concepts
- credential scanning
- secret management
- telegram bot token
- security audit

## Files
- `~/.hermes/.env.bak-20261125T155850Z`
- `~/.hermes/installs/d4bce5d81b007074/environments/4f0b6c8814a144d8a322ec75c6366246/workspace/hermes_cli/telegram_managed_bot.py`
- `~/.hermes/installs/d4bce5d81b007074/environments/4f0b6c8814a144d8a322ec75c6366246/workspace/plugins/platforms/telegram/adapter.py`
- `~/.hermes/installs/d4bce5d81b007074/environments/4f0b6c8814a144d8a322ec75c6366246/workspace/plugins/config_backends/remote/vendor/conformance/config-secret-keys.json`

_Importance: 7 · Confidence: 1_
