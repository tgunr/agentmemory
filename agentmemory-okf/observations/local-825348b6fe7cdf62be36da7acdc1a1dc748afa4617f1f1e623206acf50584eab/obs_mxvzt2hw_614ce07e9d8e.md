---
type: CommandRun
title: Freefall doctor diagnostic shows Ollama running, multiple API keys missing
description: Ran freefall.cli doctor from /Users/davec/Work/freefall; Ollama reachable, provider keys unset
resource: agentmemory://observation/obs_mxvzt2hw_614ce07e9d8e
tags: ["freefall doctor", "Ollama", "API key configuration", "system health check", "commandrun"]
timestamp: 2026-12-20T15:20:21.476233+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

A diagnostic command (freefall.cli doctor) was executed against the Freefall project. Ollama is running locally with 8 models, but most LLM provider API keys are unset, including the configured OpenRouter provider key. The brain server is running on 127.0.0.1:8765, and the system lists four actionable fixes including macOS permissions and missing environment variables.

## Facts
- Ollama version 0.40.10 reachable at http://localhost:11434/v1 with 8 models
- Missing provider keys: GEMINI_API_KEY, OPENROUTER_API_KEY, DEEPSEEK_API_KEY, AI_GATEWAY_API_KEY, OPENAI_COMPATIBLE_API_KEY, DEEPGRAM_API_KEY
- typesafe key found in $TYPESAFE_API_KEY
- Data folder /Users/davec/.freefall is private, writable (mode 0700), nothing stored yet
- Configured provider=openrouter:anthropic/claude-haiku-5.5 but OPENROUTER_API_KEY is not set
- Brain on 127.0.0.1:8765 is running; pointer lane off; safety checker uses offline 'local' checker
- Voice configured as openai:gpt-4o-mini-transcribe but OPENAI_API_KEY missing
- 4 remediation items: Screen Recording permission, Accessibility permission, OPENROUTER_API_KEY, OPENAI_API_KEY

## Concepts
- freefall doctor
- Ollama
- API key configuration
- system health check

## Files
- `/Users/davec/Work/freefall`
- `/Users/davec/.freefall`

_Importance: 5 · Confidence: 1_
