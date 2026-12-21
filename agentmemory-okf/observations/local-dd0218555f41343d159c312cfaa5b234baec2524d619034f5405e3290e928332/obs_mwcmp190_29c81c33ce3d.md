---
type: CommandRun
title: Fetched BetterTouchTool API Keys documentation
description: Downloaded and cleaned HTML from docs.folivora.ai about BTT AI Assistants API keys and models
resource: agentmemory://observation/obs_mwcmp190_29c81c33ce3d
tags: ["BetterTouchTool AI Assistants", "API keys and model configuration", "OpenAI-compatible API", "Ollama", "LM Studio", "Claude Code CLI", "Codex CLI", "OpenCode CLI", "commandrun"]
timestamp: 2026-11-11T21:25:58.544074+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 4
confidence: 1
---
# Summary

A terminal command fetched the BetterTouchTool documentation page on API Keys and Models, stripped HTML tags via Python, and printed the cleaned text. The page describes how BTT AI Assistants integrate with multiple LLM backends including cloud APIs, local servers like LM Studio and Ollama, and CLI tools such as Claude Code and Codex CLI.

## Facts
- HTTP 200 response, downloaded size=46484 bytes
- Source URL: https://docs.folivora.ai/docs/3001_hallo_ai_api_keys.html
- Saved to /tmp/btt_keys.html
- Supported backends: OpenAI/OpenAI-compatible APIs, Anthropic, ChatGPT Codex subscription, Claude Code CLI, Codex CLI, OpenCode CLI, Apple Foundation Models, local servers (LM Studio, Ollama), aggregators (OpenRouter)
- LM Studio default URL: http://127.0.0.1:1234/v1/chat/completions; Ollama default URL: http://localhost:11434/v1/chat/completions
- Setup flow: create API key, choose API type in assistant config, paste key or configure local server URL, pick model, set spending limit for paid cloud APIs

## Concepts
- BetterTouchTool AI Assistants
- API keys and model configuration
- OpenAI-compatible API
- Ollama
- LM Studio
- Claude Code CLI
- Codex CLI
- OpenCode CLI

## Files
- `/tmp/btt_keys.html`

_Importance: 4 · Confidence: 1_
