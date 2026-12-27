---
type: CommandRun
title: Read Hermes config.yaml lines 777-800
description: Terminal sed command inspected platform and plugin configuration
resource: agentmemory://observation/obs_mxyilonk_6e0829c53eb3
tags: ["YAML configuration", "plugin management", "platform configuration", "commandrun"]
timestamp: 2026-12-22T09:42:02.000178+00:00
source: agentmemory
session_id: local-e8c2a34ff470113602f35c0011b233e7f5a0aef8bbdace6c331f63a55a5e0192
importance: 3
confidence: 1
---
# Summary

A terminal command extracted lines 777-800 from /home/davec/.hermes/config.yaml, showing that Telegram and Discord platforms are disabled and a long list of LLM and integration provider plugins are disabled. The command completed successfully with no errors, providing visibility into which platforms and providers are currently active in the Hermes configuration.

## Facts
- Command: sed -n '777,800p' /home/davec/.hermes/config.yaml
- Telegram platform: enabled: false
- Discord platform: enabled: false
- Disabled plugins include alibaba-coding-plan-provider, anthropic-provider, gemini-provider, deepseek-provider, azure-foundry-provider, bedrock-provider, and others
- Exit code: 0, duration: 134ms, no error

## Concepts
- YAML configuration
- plugin management
- platform configuration

## Files
- `/home/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
