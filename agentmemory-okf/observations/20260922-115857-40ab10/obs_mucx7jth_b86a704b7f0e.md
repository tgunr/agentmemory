---
type: CommandRun
title: Scanned profile config.yaml files for token and gateway patterns
description: Searched ~/.hermes/profiles/{ai,cc,ollama,ranch,shop,systems}/config.yaml for secrets and integration keys
resource: agentmemory://observation/obs_mucx7jth_b86a704b7f0e
tags: ["YAML configuration scanning", "secret detection", "profile configuration", "Telegram gateway integration", "environment variable substitution", "commandrun"]
timestamp: 2026-09-22T17:00:53.905524+00:00
source: agentmemory
session_id: 20260922_115857_40ab10
importance: 5
confidence: 1
---
# Summary

A Python one-liner scanned six ~/.hermes/profiles/*/config.yaml files looking for credential-like and integration-related keys. The scan surfaced telegram/gateway configuration blocks and API token references across all profiles, with the systems profile being the only one enabling use_gateway: true. No hardcoded plaintext secrets were detected; tokens are referenced via environment variable substitution.

## Facts
- Ran a Python script scanning config.yaml in six hermes profiles: ai, cc, ollama, ranch, shop, systems
- Searched for needles: TELEGRAM_BOT_TOKEN, telegram_bot_token, bot_token, token:, apiToken, bot_api_token, telegram:, platforms:, gateway:
- All profiles contain platforms.telegram, gateway.telegram, and CONFLUENCE_API_TOKEN/JIRA_API_TOKEN as ${VAR} references
- The systems profile uniquely sets use_gateway: true (lines 198 and 1123); all others use use_gateway: false
- dispatch_in_gateway: true appears in cc, ollama, ranch, shop, and systems profiles
- No plaintext bot tokens were found; tokens appear only as environment variable references

## Concepts
- YAML configuration scanning
- secret detection
- profile configuration
- Telegram gateway integration
- environment variable substitution

## Files
- `~/.hermes/profiles/ai/config.yaml`
- `~/.hermes/profiles/cc/config.yaml`
- `~/.hermes/profiles/ollama/config.yaml`
- `~/.hermes/profiles/ranch/config.yaml`
- `~/.hermes/profiles/shop/config.yaml`
- `~/.hermes/profiles/systems/config.yaml`

_Importance: 5 · Confidence: 1_
