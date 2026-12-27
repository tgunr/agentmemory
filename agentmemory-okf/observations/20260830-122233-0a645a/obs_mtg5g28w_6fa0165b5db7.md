---
type: CommandRun
title: Checked Hermes Agent status on pve.local
description: Remote SSH inspection of Hermes configuration and auth state
resource: agentmemory://observation/obs_mtg5g28w_6fa0165b5db7
tags: ["Hermes Agent status", "SSH remote execution", "custom model provider", "API key configuration", "OAuth auth providers", "Python 3.11", "commandrun"]
timestamp: 2026-08-30T18:35:04.154758+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

A remote SSH command was used to inspect the Hermes Agent installation and authentication state on pve.local. The status output shows a custom provider configuration with several API keys present but many providers unset, and all checked OAuth/auth providers are logged out. The absence of output from the provider-type grep means that detail still needs a separate investigation.

## Facts
- Executed a remote SSH command to pve.local that ran Hermes status and attempted to grep for provider types in config or code.
- Hermes project path is /home/davec/.hermes/hermes-agent; Python is 3.11.15; .env file exists.
- Model is /home/davec/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf; provider is Custom endpoint.
- API keys are configured for OpenRouter, OpenAI, Google/Gemini, xAI/Grok, Browser Use, and FAL; DeepSeek, NVIDIA NIM, Z.AI/GLM, Kimi, StepFun Step Plan, MiniMax, MiniMax-CN, DeepInfra, Firecrawl, Tavily, Browserbase, ElevenLabs, GitHub, and Anthropic are not set.
- Auth providers show Nous Portal, OpenAI Codex, and Qwen OAuth as not logged in; auth file is /home/davec/.hermes/auth.json.
- OpenAI Codex auth reports no Codex credentials stored and suggests running hermes auth; Nous Portal suggests hermes portal; Qwen OAuth suggests qwen auth qwen-oauth.
- The provider-type grep did not return visible output in the captured result.
- The command exited with code 0.

## Concepts
- Hermes Agent status
- SSH remote execution
- custom model provider
- API key configuration
- OAuth auth providers
- Python 3.11

## Files
- `/home/davec/.hermes/hermes-agent`
- `/home/davec/.hermes/auth.json`
- `/home/davec/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf`

_Importance: 5 · Confidence: 1_
