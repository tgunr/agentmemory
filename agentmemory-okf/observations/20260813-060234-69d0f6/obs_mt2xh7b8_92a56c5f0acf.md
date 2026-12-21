---
type: Search
title: Apple Notes search for HUGGINGFACE_TOKENS returned key sync index
description: Apple MCP notes search hit a secrets-sync index plus a HuggingFace token note
resource: agentmemory://observation/obs_mt2xh7b8_92a56c5f0acf
tags: ["secrets management", "Apple Notes as credential store", "keys.zsh environment variable sync", "API key mapping and deduplication", "search"]
timestamp: 2026-08-21T12:31:00.162420+00:00
source: agentmemory
session_id: 20260813_060234_69d0f6
importance: 6
confidence: 1
---
# Summary

A search of Apple Notes for "HUGGINGFACE_TOKENS" surfaced a notes-to-zsh secrets sync index and a note listing two HuggingFace token values. The note describes an intentional pattern where Apple Notes hold API credentials mirrored into environment variables, so the token values should never be duplicated into prompts or logs. This matters because credentials exist in two stores (Apple Notes and zsh) plus possible legacy duplicate notes.

## Facts
- Apple Notes contains a note titled "API Keys Sync Index - Apple Notes ↔ keys.zsh" (last updated July 9, 2025) mapping note names to environment variable names and repository variables.
- The HUGGINGFACE_TOKENS note maps the placeholder to two concrete variables: HUGGINGFACE_MISTRAL_TOKEN and HUGGINGFACE_CSM_TOKEN; both values are stored in the note itself.
- Other mappings in the index: GITHUB_TOKENS → multiple GITHUB_TOKEN_* plus BITBUCKET_APP_KEY; MISTRAL_API_KEYS → MISTRAL_API_KEY_1/MISTRAL_API_KEY_2; DISCORD_BOT_TOKEN → DISCORD_BOT_TOKEN; OPENROUTER_API_KEY → OPENROUTER_API_KEY; CLOUDFLARE_TOKENS → multiple CLOUDFLARE_*; ATLASSIAN_API_KEYS → ATLASSIAN_ORG_ID and ATLASSIAN_API_KEY; ELEVENLABS_API_KEY → ELEVENLABS_API_KEY.
- Keys present in zsh but without a corresponding Apple Note: GEMINI_API_KEY, GOOGLE_SEARCH_API_KEY, GOOGLE_MAPS_API_KEY, OPENAI_API_KEY, OPENAI_ORG_ID, OPENAI_PERSONAL_KEY, ANTHROPIC_API_KEY, HOMEBREW_GITHUB_API_TOKEN.
- Legacy notes flagged for review/deletion because replaced: Git Tokens, HuggingFace Token, Discord Token, Cloudflare, Mistral, Atlassian, ElevenLabs.

## Concepts
- secrets management
- Apple Notes as credential store
- keys.zsh environment variable sync
- API key mapping and deduplication

## Files
- `keys.zsh`
- `HUGGINGFACE_TOKENS (Apple Note)`
- `API Keys Sync Index - Apple Notes ↔ keys.zsh (Apple Note)`

_Importance: 6 · Confidence: 1_
