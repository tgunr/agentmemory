---
type: CommandRun
title: Searched docs for OpenRouter and DeepSeek references
description: grep command in /Users/davec/Work/freefall across docs index pages
resource: agentmemory://observation/obs_mxw15y9l_6ac1aa1dd1d1
tags: ["OpenRouter", "DeepSeek", "documentation search", "LLM model providers", "commandrun"]
timestamp: 2026-12-20T15:58:22.137957+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 3
confidence: 1
---
# Summary

A terminal search was run to find OpenRouter and DeepSeek mentions in Freefall documentation HTML files. Matches were found in docs/index.html and docs/best-openai-skydive-alternatives/index.html, confirming both providers are documented as supported model options. This verifies documentation coverage of third-party LLM providers for the project.

## Facts
- Command: grep -rn "OpenRouter|DeepSeek" docs/index.html docs/*/index.html 2>/dev/null | grep -v what-leaves-your-computer | head -10
- Working directory: /Users/davec/Work/freefall
- docs/index.html references OpenRouter in meta description, JSON-LD description, and feature list alongside OpenAI, Anthropic, Gemini, Ollama, LM Studio
- docs/best-openai-skydive-alternatives/index.html references OpenRouter and DeepSeek in model comparisons and API keys columns
- Freefall v0.3.0 dated 17 Dec 2026 mentioned with 24,000+ GitHub stars and 4,300+ forks

## Concepts
- OpenRouter
- DeepSeek
- documentation search
- LLM model providers

## Files
- `docs/index.html`
- `docs/best-openai-skydive-alternatives/index.html`

_Importance: 3 · Confidence: 1_
