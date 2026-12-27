---
type: FileRead
title: Read OpenAI LLM provider source file
description: agentmemory project, providers/openai.ts
resource: agentmemory://observation/obs_mwuutw04_17ea3371ac23
tags: ["OpenAI provider", "MemoryProvider interface", "LLM compression and summarization", "agentmemory", "fileread"]
timestamp: 2026-11-24T15:33:33.124379+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 3
confidence: 1
---
# Summary

A read_file tool call retrieved the OpenAI provider source from the agentmemory project. The file defines OpenAIProvider, which implements MemoryProvider and uses raw fetch to call OpenAI-compatible LLM endpoints for memory compression and summarization. Both compress and summarize delegate to a shared call method, supporting multiple providers including Azure OpenAI, DeepSeek, SiliconFlow, vLLM, LM Studio, and Ollama.

## Facts
- Tool read_file retrieved /Users/davec/MCP_Local/agentmemory/src/providers/openai.ts in 37ms with status ok
- File defines OpenAIProvider class implementing MemoryProvider interface with name "openai"
- Provider uses raw fetch (no SDK) to support OpenAI-compatible endpoints: OpenAI, Azure OpenAI, DeepSeek, SiliconFlow, vLLM, LM Studio, Ollama
- Default model is gpt-5.6-luna; default timeout is 60_000 ms
- Required env var OPENAI_API_KEY; optional vars include OPENAI_BASE_URL, OPENAI_MODEL, OPENAI_API_VERSION, OPENAI_TIMEOUT_MS, AGENTMEMORY_LLM_TIMEOUT_MS, MAX_TOKENS, OPENAI_REASONING_EFFORT
- compress() and summarize() methods both delegate to an internal call() method

## Concepts
- OpenAI provider
- MemoryProvider interface
- LLM compression and summarization
- agentmemory

## Files
- `/Users/davec/MCP_Local/agentmemory/src/providers/openai.ts`

_Importance: 3 · Confidence: 1_
