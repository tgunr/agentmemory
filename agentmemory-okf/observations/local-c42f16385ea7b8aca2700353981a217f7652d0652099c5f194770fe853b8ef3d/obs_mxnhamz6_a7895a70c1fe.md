---
type: CommandRun
title: Inspect Hermes Configuration Files
description: Examining config.yaml and systems config for platform and plugin settings
resource: agentmemory://observation/obs_mxnhamz6_a7895a70c1fe
tags: ["YAML configuration", "plugin management", "platform integration", "hermes-signal", "commandrun"]
timestamp: 2026-12-14T16:19:59.058348+00:00
source: agentmemory
session_id: local-c42f16385ea7b8aca2700353981a217f7652d0652099c5f194770fe853b8ef3d
importance: 4
confidence: 1
---
# Summary

The user executed sed commands to inspect specific line ranges in ~/.hermes/config.yaml and ~/.hermes/profiles/systems/config.yaml. This was done to understand the current state of platform integrations, plugin availability, and messaging service configurations.

## Facts
- discord and telegram streaming are currently disabled in config.yaml
- Telegram features include browser, clarify, code_execution, computer_use, connections, context_engine, cronjob, and delegation
- HomeAssistant is integrated with teams, telegram, webhook, and discord
- Plugins like alibaba-coding-plan-provider and anthropic-provider are currently disabled
- OpenAI whisper-1 model is configured for local provider

## Concepts
- YAML configuration
- plugin management
- platform integration
- hermes-signal

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/systems/config.yaml`

_Importance: 4 · Confidence: 1_
