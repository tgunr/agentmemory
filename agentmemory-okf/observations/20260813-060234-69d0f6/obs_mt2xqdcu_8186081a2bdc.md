---
type: Search
title: Apple Notes search reveals HUGGINGFACE_TOKENS and API key index
description: mcp__apple_mcp__notes search for HUGGINGFACE_TOKENS
resource: agentmemory://observation/obs_mt2xqdcu_8186081a2bdc
tags: ["API key management", "environment variables", "credential synchronization", "Apple Notes", "search"]
timestamp: 2026-08-21T12:38:07.897946+00:00
source: agentmemory
session_id: 20260813_060234_69d0f6
importance: 5
confidence: 1
---
# Summary

A search of Apple Notes for HUGGINGFACE_TOKENS returned an API key synchronization index containing HuggingFace tokens (one active, one expired) and references to environment variables for multiple AI and cloud services. The document also lists keys present in zsh that lack corresponding Apple Notes entries.

## Facts
- Searched Apple Notes for "HUGGINGFACE_TOKENS"
- Found HUGGINGFACE_MISTRAL_TOKEN and HUGGINGFACE_CSM_TOKEN (marked DEAD/EXPIRED 401 - do not use)
- API_KEYS_SYNC_INDEX maps Apple Notes to environment variables for GitHub, Discord, Mistral, ElevenLabs, OpenRouter, Cloudflare, Atlassian
- Keys exist in zsh but lack Apple Notes entries: GEMINI_API_KEY, GOOGLE_SEARCH_API_KEY, GOOGLE_MAPS_API_KEY, OPENAI_API_KEY, OPENAI_ORG_ID, OPENAI_PERSONAL_KEY, ANTHROPIC_API_KEY, HOMEBREW_GITHUB_API_TOKEN
- Document last updated July 9, 2025

## Concepts
- API key management
- environment variables
- credential synchronization
- Apple Notes

_Importance: 5 · Confidence: 1_
