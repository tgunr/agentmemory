---
type: discovery
title: Hermes worker profile .env is empty; cc profile .env is an unset template
description: Inspection of ~/.hermes/profiles/worker/.env and profiles/cc/.env
resource: agentmemory://observation/obs_muqod3ah_c12dcada429e
tags: ["Hermes profiles", "environment configuration", "API key inheritance", "discovery"]
timestamp: 2026-10-02T08:02:02.331385+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 4
confidence: 1
---
# Summary

The worker profile has no credentials configured at all, and the cc profile only ships the commented template, so any LLM provider key must come from the shell environment or root ~/.hermes/.env rather than a profile-specific file. This matters for diagnosing why the worker profile may lack provider access: its .env is effectively blank.

## Facts
- profiles/worker/.env contains only the header comment block; no API keys or active entries are set
- profiles/cc/.env is the default template listing all supported providers (OpenRouter, NovitaAI, Gemini, Ollama, z.ai, Kimi, Arcee, MiniMax, OpenCode, Hugging Face, Qwen, etc.) but every key is commented out
- Neither profile .env defines KILOCODE_API_KEY or any active secret
- The grep for HERMES_HOME/.env handling in hermes-agent/hermes_cli/config_env.py returned no visible matches in the truncated output

## Concepts
- Hermes profiles
- environment configuration
- API key inheritance

## Files
- `~/.hermes/profiles/worker/.env`
- `~/.hermes/profiles/cc/.env`

_Importance: 4 · Confidence: 1_
