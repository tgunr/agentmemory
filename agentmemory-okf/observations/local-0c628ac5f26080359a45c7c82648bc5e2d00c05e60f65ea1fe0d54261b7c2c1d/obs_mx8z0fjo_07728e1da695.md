---
type: CommandRun
title: Extracted config sections from ~/.hermes/config.yaml
description: sed command pulled specific line ranges from Hermes agent configuration
resource: agentmemory://observation/obs_mx8z0fjo_07728e1da695
tags: ["Hermes agent configuration", "YAML config inspection", "local AI model provider", "terminal backend settings", "commandrun"]
timestamp: 2026-12-04T12:39:23.316951+00:00
source: agentmemory
session_id: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d
importance: 3
confidence: 1
---
# Summary

A terminal command extracted targeted line ranges from the Hermes configuration YAML to inspect agent settings. The output reveals platform integrations, model providers, plugin disable list, telemetry opts, and terminal container limits, giving a snapshot of the running Hermes agent's configuration without modifying any files.

## Facts
- Command: sed -n '290,300p;388,400p;455,465p;800,845p;1240,1260p' ~/.hermes/config.yaml
- Exit code 0, no error, duration 88ms
- Config shows persist_prompts: true, persistent_output_max_lines: 200, personality: technical
- Platforms configured: discord, telegram, slack, teams, whatsapp, yuanbao
- Local model: mistral-nemo:latest; OpenAI provider with whisper-1 model
- Telegram allowed_chats is empty; rich_messages enabled, reactions disabled
- Terminal backend: local, container_memory: 5120, container_disk: 51200, container_cpu: 1
- Many providers disabled in plugins including anthropic, azure, bedrock, openai, etc.

## Concepts
- Hermes agent configuration
- YAML config inspection
- local AI model provider
- terminal backend settings

## Files
- `~/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
