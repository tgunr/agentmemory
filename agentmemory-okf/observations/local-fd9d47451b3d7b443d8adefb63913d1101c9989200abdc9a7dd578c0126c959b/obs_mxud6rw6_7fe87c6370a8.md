---
type: FileRead
title: Read OpenAI provider implementation in agentmemory
description: Inspected src/providers/openai.ts lines 60-110 to understand how LLM calls are configured and executed
resource: agentmemory://observation/obs_mxud6rw6_7fe87c6370a8
tags: ["OpenAI-compatible provider", "Azure OpenAI detection", "environment-based configuration", "chat completion request building", "memory compression", "fileread"]
timestamp: 2026-12-19T11:59:23.574757+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 3
confidence: 1
---
# Summary

A developer inspected the OpenAI provider source in the agentmemory project to see how model configuration, Azure detection, and chat completion requests are wired. The snippet shows a minimal provider abstraction where compression and summarization share one call path, which matters for understanding how memory operations route to LLMs.

## Facts
- Constructor stores model, maxTokens, baseUrl (normalizeBaseUrl of baseURL or OPENAI_BASE_URL env var), reasoningEffort (OPENAI_REASONING_EFFORT or undefined), timeoutMs (resolveTimeout()), azureApiVersion (OPENAI_API_VERSION or DEFAULT_AZURE_API_VERSION), and isAzure via detectAzure(this.baseUrl).
- Both compress() and summarize() delegate to a private call() method, so the provider handles both operations with identical chat-completion logic.
- call() POSTs to buildChatUrl(this.baseUrl, this.isAzure, this.azureApiVersion) with body containing model, max_tokens, stream: false, and messages as [system, user] entries.
- reasoning_effort is added to the body only when this.reasoningEffort is set; request uses fetchWithTimeout with headers from buildAuthHeaders(this.apiKey, this.isAzure) and the configured timeout.
- Non-ok responses throw an Error formatted as `OpenAI API error (${response.status}): ${text}` with the response body text.

## Concepts
- OpenAI-compatible provider
- Azure OpenAI detection
- environment-based configuration
- chat completion request building
- memory compression

## Files
- `/opt/mcp/agentmemory/src/providers/openai.ts`

_Importance: 3 · Confidence: 1_
