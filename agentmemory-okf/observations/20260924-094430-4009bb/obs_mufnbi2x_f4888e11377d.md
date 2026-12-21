---
type: FileRead
title: Read Hermes systems profile .env configuration
description: First 200 lines of /Users/davec/.hermes/profiles/systems/.env show commented LLM provider template
resource: agentmemory://observation/obs_mufnbi2x_f4888e11377d
tags: ["Hermes Agent", "environment configuration", "LLM provider", "OpenRouter", ".env template", "API key management", "configuration precedence", "fileread"]
timestamp: 2026-09-24T14:47:20.643260+00:00
source: agentmemory
session_id: 20260924_094430_4009bb
importance: 3
confidence: 1
---
# Summary

Inspected the Hermes agent environment file for the "systems" profile to learn the supported LLM provider configuration. The file is a template with all keys commented out and secrets redacted; it documents per-provider API key and base URL overrides plus the note that default model selection now lives in ~/.hermes/config.yaml rather than .env.

## Facts
- File path: /Users/davec/.hermes/profiles/systems/.env
- Header comment: Hermes Agent Environment Configuration; instructs copying file to .env and filling in API keys
- All provider entries are commented out in the visible portion (no live keys)
- OpenRouter is the primary/all LLM routing provider; default model is configured in ~/.hermes/config.yaml (model.default), changed via 'hermes model' or 'hermes setup'
- LLM_MODEL is no longer read from .env — kept for reference only (previously anthropic/claude-opus-4.6)
- Documented providers: OPENROUTER_API_KEY, NOVITA_API_KEY / NOVITA_BASE_URL (https://api.novita.ai/openai/v1), GOOGLE_API_KEY / GEMINI_API_KEY / GEMINI_BASE_URL (https://generativelanguage.googleapis.com/v1beta/openai), OLLAMA_API_KEY / OLLAMA_BASE_URL (https://ollama.com/v1), GLM_API_KEY / GLM_BASE_URL (https://api.z.ai/api/paas/v4), KIMI_API_KEY / KIMI_BASE_URL (sk-kimi- keys default to https://api.kimi.com/coding/v1; legacy Moonshot use https://api.moonshot.ai/v1 or https://api.moonshot.cn/v1), KIMI_CN_API_KEY, ARCEEAI_API_KEY / ARCEE_BASE_URL, MiniMax keys
- Output was truncated past the MiniMax section

## Concepts
- Hermes Agent
- environment configuration
- LLM provider
- OpenRouter
- .env template
- API key management
- configuration precedence

## Files
- `/Users/davec/.hermes/profiles/systems/.env`
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
