---
type: FileRead
title: Read disclosure.rs: hosted-service disclosure logic
description: Reading the Rust core client's disclosure module for session.created provider disclosure
resource: agentmemory://observation/obs_mxw0u9jl_209a8acb9b15
tags: ["disclosure", "session.created", "vendor routing", "self-hosted servers", "offline providers", "Rust", "fileread"]
timestamp: 2026-12-20T15:49:16.881291+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 2
confidence: 1
---
# Summary

The agent read the disclosure module in the Rust core client to understand how the app reports which hosted AI services receive data. This matters for consistent, privacy-honest disclosure across clients and for avoiding leaking self-hosted/loopback endpoints.

## Facts
- File documents which hosted services the brain sends screen/text/audio to, derived from `session.created` (provider, decider, stt) so the client discloses at the start of every run, mirroring the Mac app's disclosure.
- OFFLINE const lists specs that send nothing anywhere, including self-run speech models (audio/local_speech.py): "local", "heuristic", "none", "fake", "off", "whisper-local", "parakeet", "canary", "whisper".
- `company(vendor)` maps vendor ids to display names: openrouter->OpenRouter; openai/openai-responses/openai-realtime/realtime/openai-decisions/decisions/chatgpt/codex->OpenAI; anthropic/claude->Anthropic; gemini/google/gemini-live/gemini-computer-use->Google; deepseek->DeepSeek; dashscope/qwen/qwen-omni->Alibaba Cloud; vercel; groq; jev/typesafe->TypeSafe; unknown returns None.
- `model_company(model)` parses the prefix before '/' in model ids like `google/gemini-3.1-flash-lite`, mapping prefixes including google, openai, anthropic, meta-llama/meta->Meta, mistralai/mistral->Mistral, qwen->Alibaba Cloud, x-ai/xai->xAI, deepseek, moonshotai->Moonshot AI, z-ai->Zhipu AI, amazon, microsoft, cohere.
- `self_hosted(vendor)` maps ollama, lmstudio, vllm, nemotron, openai-compatible to names.
- Disclosure rules: offline checks, push-to-talk off, and speech-to-text on this computer send nothing; self-hosted servers (Ollama, LM Studio, vLLM, Nemotron, OpenAI-compatible) are named only when the address is not loopback; unlike the app, an unknown vendor is named by its own id rather than omitted.

## Concepts
- disclosure
- session.created
- vendor routing
- self-hosted servers
- offline providers
- Rust

## Files
- `/Users/davec/Work/freefall/clients/core/src/disclosure.rs`

_Importance: 2 · Confidence: 1_
