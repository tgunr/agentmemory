---
type: CommandRun
title: Inspected Hermes profile configs for gateway/platform context
description: Python script read config.yaml across ai, cc, ollama, ranch, shop, systems profiles
resource: agentmemory://observation/obs_mucx8jbd_0cf141e61733
tags: ["Hermes profile configuration", "YAML config inspection", "gateway settings", "multi-profile config", "commandrun"]
timestamp: 2026-09-22T17:01:39.909130+00:00
source: agentmemory
session_id: 20260922_115857_40ab10
importance: 4
confidence: 1
---
# Summary

A Python one-liner inspected six Hermes profile config.yaml files, printing surrounding lines for platform/telegram/gateway_context matches. It revealed that most profiles have use_gateway set to false, while the systems profile uniquely enables it (use_gateway: true). This helps identify which profiles route through the gateway versus operating locally.

## Facts
- Command scanned ~/.hermes/profiles/{ai,cc,ollama,ranch,shop,systems}/config.yaml
- Sections matched included memory settings, browser config, and gateway-related blocks
- use_gateway is false for ai, cc, ollama, ranch, and shop profiles
- use_gateway is true for the systems profile (line 198)
- ai profile has tts provider kittentts with use_gateway false and memory enabled
- Other profiles share similar browser settings: inactivity_timeout 120, command_timeout 30, record_sessions false, cloud_provider local
- Output was truncated at the end of the systems profile block

## Concepts
- Hermes profile configuration
- YAML config inspection
- gateway settings
- multi-profile config

## Files
- `~/.hermes/profiles/ai/config.yaml`
- `~/.hermes/profiles/cc/config.yaml`
- `~/.hermes/profiles/ollama/config.yaml`
- `~/.hermes/profiles/ranch/config.yaml`
- `~/.hermes/profiles/shop/config.yaml`
- `~/.hermes/profiles/systems/config.yaml`

_Importance: 4 · Confidence: 1_
