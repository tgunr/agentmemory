---
type: FileRead
title: Provider registry and factory in freefall/providers/__init__.py
description: Read via post_tool_call hook; file contains VENDOR alias map and get_provider() factory
resource: agentmemory://observation/obs_mxw0rjne_98e7a4b3aaf8
tags: ["Provider registry", "Factory pattern", "Lazy imports", "Vendor alias mapping", "fileread"]
timestamp: 2026-12-20T15:47:10.010713+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 7
confidence: 1
---
# Summary

The agent read the provider registry module that serves as the central factory for LLM providers. It maps vendor string aliases to internal module names and provides get_provider() to lazily import and instantiate providers via module.create() or a suffix-matched class fallback. This is the core extensibility point for adding new LLM backends.

## Facts
- File path: /Users/davec/Work/freefall/src/freefall/providers/__init__.py
- Tool: read_file, status ok, duration 31 ms
- VENDORS dict maps vendor aliases to module names (openai->openai_responses, anthropic/claude->anthropic, gemini/google->gemini, ollama/lmstudio/vllm->openai_compatible, chatgpt/codex->chatgpt, fake->fake, etc.)
- instantiate() calls module.create(rest, config) or falls back to a class whose name ends with the given suffix
- get_provider() splits spec into vendor/model, validates unknown vendors, lazily imports the provider module, and instantiates via instantiate()
- __all__ exports: get_provider, VENDORS, Provider, Message, Frame, ToolSpec, StreamTiming, ProviderError
- Special-case: chatgpt and codex providers do not require a model in the spec

## Concepts
- Provider registry
- Factory pattern
- Lazy imports
- Vendor alias mapping

## Files
- `/Users/davec/Work/freefall/src/freefall/providers/__init__.py`

_Importance: 7 · Confidence: 1_
