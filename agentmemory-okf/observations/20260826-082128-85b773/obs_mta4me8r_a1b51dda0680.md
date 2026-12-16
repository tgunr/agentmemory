---
type: FileRead
title: Read Hermes configuration file
description: Examining platform toolsets and disabled plugins in config.yaml
resource: agentmemory://observation/obs_mta4me8r_a1b51dda0680
tags: ["configuration management", "platform toolsets", "plugin architecture", "platform_toolsets", "fileread"]
timestamp: 2026-08-26T13:25:22.966433+00:00
source: agentmemory
session_id: 20260826_082128_85b773
importance: 4
confidence: 1
---
# Summary

The user read a segment of the Hermes configuration file to understand the available platform toolsets and the current status of plugins. This reveals which integrations are active and which providers are explicitly disabled.

## Facts
- The config file defines platform_toolsets for various interfaces including CLI, Discord, Google Chat, HomeAssistant, QQBot, Signal, Slack, Teams, Telegram, WhatsApp, and Yuanbao.
- CLI and Telegram toolsets include browser, clarify, code_execution, computer_use, and others.
- Several plugins are currently listed under the 'disabled' section, including alibaba-provider, anthropic-provider, bedrock-provider, deepseek-provider, and others.

## Concepts
- configuration management
- platform toolsets
- plugin architecture
- platform_toolsets

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
