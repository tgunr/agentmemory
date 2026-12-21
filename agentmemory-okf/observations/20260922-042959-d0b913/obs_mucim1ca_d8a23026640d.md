---
type: discovery
title: Agent Providers BYOP/BYOK settings page analysis
description: vision_analyze tool observation of AI provider configuration UI
resource: agentmemory://observation/obs_mucim1ca_d8a23026640d
tags: ["BYOP (Bring Your Own Provider)", "BYOK (Bring Your Own Key)", "AI agent provider configuration", "settings.toml", "system keychain storage", "discovery"]
timestamp: 2026-09-22T10:12:15.557942+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

The vision_analyze tool processed a screenshot of an AI agent platform's Agent Providers settings page, revealing BYOP/BYOK functionality where users can configure custom AI model providers with API endpoints and keys. The page shows a selected custom provider named "Kilo" using OpenAI API type with 461 models, including a kilo-auto/balanced model. This discovery documents the UI structure and provider configuration capabilities for future reference.

## Facts
- Screenshot shows dark-mode "Agent providers" settings page for an AI agent orchestration platform
- Left sidebar navigation: Settings selected; middle sidebar shows Agents section expanded with Providers sub-page active
- Page supports Bring Your Own Provider (BYOP) and Bring Your Own Key (BYOK); provider metadata stored in local settings.toml, API keys in system keychain
- Quick add catalog lists providers including 302.AI (117), Abacus (108), ablationer.ai (3), above.dev (8), AgentRouter (5), Agnes AI (3), AI-ROUTER (5), AI21 Labs (2), with 215 additional hidden
- Custom provider form for "Kilo": API Type OpenAI, Base URL https://api.kilo.ai/api/gateway, API Key masked, 461 models configured
- First visible model row: Display name "Kilo Auto Balanced", Model ID "kilo-auto/balanced", Context 1000000 tokens, Output 65536 tokens
- Image path: /Users/davec/.hermes/images/upload_20260922_045806_1.png

## Concepts
- BYOP (Bring Your Own Provider)
- BYOK (Bring Your Own Key)
- AI agent provider configuration
- settings.toml
- system keychain storage

## Files
- `/Users/davec/.hermes/images/upload_20260922_045806_1.png`

_Importance: 5 · Confidence: 1_
