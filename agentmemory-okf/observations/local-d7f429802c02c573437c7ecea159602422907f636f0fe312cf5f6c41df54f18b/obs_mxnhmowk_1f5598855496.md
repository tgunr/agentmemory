---
type: CommandRun
title: Inspect Telegram Integration Configuration
description: Searching environment variables, system profiles, and gateway settings
resource: agentmemory://observation/obs_mxnhmowk_1f5598855496
tags: ["telegram integration", "webhook vs long polling", "configuration management", "gateway configuration", "commandrun"]
timestamp: 2026-12-14T16:29:21.428053+00:00
source: agentmemory
session_id: local-d7f429802c02c573437c7ecea159602422907f636f0fe312cf5f6c41df54f18b
importance: 5
confidence: 1
---
# Summary

The user executed a complex grep/sed command chain to audit Telegram configuration across multiple files. This reveals the environment variable structure, system-level profile settings, and the gateway block configuration for the Telegram integration.

## Facts
- TELEGRAM_BOT_TOKEN and TELEGRAM_ALLOWED_USERS are defined in ~/.hermes/.env
- Telegram supports both long polling and webhook modes via TELEGRAM_WEBHOOK_URL
- System profile ~/.hermes/profiles/systems/config.yaml has telegram streaming enabled
- Gateway configuration in ~/.hermes/config.yaml includes telegram settings for allowed_chats and rich_messages
- Telegram is integrated with several capabilities: browser, clarify, code_execution, and computer_use

## Concepts
- telegram integration
- webhook vs long polling
- configuration management
- gateway configuration

## Files
- `~/.hermes/.env`
- `~/.hermes/profiles/systems/config.yaml`
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
