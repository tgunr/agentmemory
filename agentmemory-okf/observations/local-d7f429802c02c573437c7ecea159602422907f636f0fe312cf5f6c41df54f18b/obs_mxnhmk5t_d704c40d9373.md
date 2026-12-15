---
type: CommandRun
title: Inspect Hermes configuration and directory
description: Listing ~/.hermes/ and searching for Telegram settings in config.yaml
resource: agentmemory://observation/obs_mxnhmk5t_d704c40d9373
tags: ["YAML configuration", "Telegram integration", "Feature flags", "commandrun"]
timestamp: 2026-12-14T16:29:15.281542+00:00
source: agentmemory
session_id: local-d7f429802c02c573437c7ecea159602422907f636f0fe312cf5f6c41df54f18b
importance: 3
confidence: 1
---
# Summary

The user executed a command to list the contents of the ~/.hermes/ directory and grep for Telegram-related configurations within config.yaml. This was done to understand the current Telegram integration state and available feature flags.

## Facts
- The ~/.hermes/ directory contains various backup files for config.yaml (e.g., config.yaml.bak-20261211T120227Z).
- Telegram settings in config.yaml include streaming, resume display settings, and various capabilities (browser, clarify, code_execution, computer_use, etc.).
- Telegram is currently marked as enabled: false in one section of the config.
- Telegram configuration includes allowed_chats and rich_messages settings.

## Concepts
- YAML configuration
- Telegram integration
- Feature flags

## Files
- `~/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
