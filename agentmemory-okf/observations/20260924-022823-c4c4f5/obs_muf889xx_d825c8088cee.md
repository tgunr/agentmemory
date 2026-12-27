---
type: discovery
title: Token-hunt script exposes numerous API keys and credentials
description: Ran bash /tmp/token-hunt.sh to scan for secrets on local system
resource: agentmemory://observation/obs_muf889xx_d825c8088cee
tags: ["API key management", "secret scanning", "credential exposure", "macOS keychain", "environment variables", "キー管理", "discovery"]
timestamp: 2026-09-24T07:44:55.863302+00:00
source: agentmemory
session_id: 20260924_022823_c4c4f5
importance: 8
confidence: 1
---
# Summary

A token-hunting script was run against the local system and discovered a large concentration of API keys and credentials. It revealed synchronized secrets between Apple Notes and shell environment variables, identified keys stored in zsh without corresponding documentation, and found Cloudflare-related tokens in the macOS keychain. This represents a significant security exposure of service credentials on the developer machine.

## Facts
- Command executed: bash /tmp/token-hunt.sh with 60s timeout, exit code 0
- Script synchronizes Apple Notes with keys.zsh environment variables; last updated July 9, 2025
- Synced key groups: GITHUB_TOKENS/BITBUCKET_APP_KEY, HUGGINGFACE_TOKENS, DISCORD_BOT_TOKEN, MISTRAL_API_KEYS, ELEVENLABS_API_KEY, OPENROUTER_API_KEY, CLOUDFLARE_TOKENS, ATLASSIAN_API_KEYS
- Keys present in zsh but missing Apple Notes: GEMINI_API_KEY, GOOGLE_SEARCH_API_KEY, GOOGLE_MAPS_API_KEY, OPENAI_API_KEY, OPENAI_ORG_ID, OPENAI_PERSONAL_KEY, ANTHROPIC_API_KEY, HOMEBREW_GITHUB_API_TOKEN
- macOS keychain contains Cloudflare tokens including com.apple.NetworkServiceProxy.PrivateAccessTokens.Tokens and ProxyToken entries for dap.pat-issuer.cloudflare.com and CloudFlare_OHTTP_Relay_Carry_Staging
- Several old notes flagged for review/deletion (Git Tokens, HuggingFace, Discord, Cloudflare, Mistral, Atlassian, ElevenLabs)

## Concepts
- API key management
- secret scanning
- credential exposure
- macOS keychain
- environment variables
- キー管理

## Files
- `/tmp/token-hunt.sh`

_Importance: 8 · Confidence: 1_
