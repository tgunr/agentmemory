---
type: CommandRun
title: Inspected Hermes agent configuration YAML
description: Ran sed on ~/.hermes/config.yaml from hermes-agent directory
resource: agentmemory://observation/obs_muwdrv01_ebe66e04ec63
tags: ["Hermes agent configuration", "YAML config", "LLM provider routing", "TTS providers", "性格提示词 / personality prompts", "commandrun"]
timestamp: 2026-10-06T07:52:12.719039+00:00
source: agentmemory
session_id: 20261006_025135_6b8442
importance: 3
confidence: 1
---
# Summary

The agent read sections of its Hermes configuration file to review agent behavior settings, defined personalities, approval rules, and auxiliary AI/voice service providers. The config shows a multi-provider LLM and TTS setup with smart approval mode and three custom personas.

## Facts
- Config file: ~/.hermes/config.yaml, _config_version: 49
- Agent settings: api_max_retries 3, clarify_timeout 600, max_turns 60, reasoning_effort medium, coding_context auto, verbose false
- Custom personalities defined: hype, kawaii, surfer
- Approvals mode: smart, timeout 600, cron_mode deny, destructive_slash_confirm false
- Auxiliary approval provider: kilocode, model kilo-auto/free
- Voice/TTS providers configured: elevenlabs, gemini, mistral, neutts; platforms discord and telegram

## Concepts
- Hermes agent configuration
- YAML config
- LLM provider routing
- TTS providers
- 性格提示词 / personality prompts

## Files
- `~/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
