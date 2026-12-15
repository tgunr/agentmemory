---
type: discovery
title: Skill Discovery: api-access
description: Exploring Hermes skill metadata for API integration and credential management
resource: agentmemory://observation/obs_mx9gghya_e42448f9bd79
tags: ["API authentication", "credential management", "dotenv parsing", "third-party API integration", "SDK reverse engineering", "discovery"]
timestamp: 2026-12-04T20:47:46.402656+00:00
source: agentmemory
session_id: 20261204_144635_356f49
importance: 5
confidence: 1
---
# Summary

The agent queried the 'skill_view' tool for the 'api-access' skill. This revealed a structured methodology for testing third-party APIs, managing local credentials, and specific provider implementation details (URLs, headers, and known error behaviors).

## Facts
- The 'api-access' skill provides documentation on third-party API endpoints, auth styles, and key testing.
- Credentials should be searched in Apple Notes, ~/.hermes/.env, or shell rc files.
- Hermes parses .env files directly; users should use grep/cut instead of 'source' to avoid command errors.
- Verified providers include Abacus.AI, Kilo AI Gateway, and Apple Music.
- Kilo AI Gateway is OpenAI-compatible but lacks FIM /completions support.

## Concepts
- API authentication
- credential management
- dotenv parsing
- third-party API integration
- SDK reverse engineering

## Files
- `~/.hermes/.env`
- `references/abacus-ai.md`
- `references/kilo-gateway.md`
- `references/apple-music.md`
- `references/client-key-wiring.md`

_Importance: 5 · Confidence: 1_
