---
type: CommandRun
title: Inspected agentmemory .env configuration
description: Read /Users/davec/.agentmemory/.env to determine active LLM/embedding providers and interval settings
resource: agentmemory://observation/obs_mrto2al6_d0e3dc991495
tags: ["agentmemory", "environment configuration", "LLM provider detection", "BM25/vector hybrid search", "noop mode", "secret redaction", "commandrun"]
timestamp: 2026-07-20T20:17:50.103333+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 4
confidence: 1
---
# Summary

The agent inspected the agentmemory env file to identify configured LLM/embedding providers and scheduling intervals. The visible content was only the commented default template with secrets redacted and the grep results truncated, so no real provider or interval values could be confirmed.

## Facts
- Target file is /Users/davec/.agentmemory/.env; output is a commented default template, so keys are OFF by default and agentmemory runs in noop mode without a provider key.
- LLM provider detection order: OPENAI_API_KEY → MINIMAX_API_KEY → ANTHROPIC_API_KEY → GEMINI_API_KEY → OPENROUTER_API_KEY → noop.
- Embedding detection order: EMBEDDING_PROVIDER override → GEMINI_API_KEY → OPENAI_API_KEY → VOYAGE_API_KEY → COHERE_API_KEY → OPENROUTER_API_KEY → local Xenova/all-MiniLM-L6-v2 (384-dim); without a key search is BM25-only.
- Auth uses AGENTMEMORY_SECRET bearer token for REST API/viewer/plugins; endpoints are open on loopback without a secret.
- Search tuning variables documented: BM25_WEIGHT, VECTOR_WEIGHT, AGENTMEMORY_GRAPH_WEIGHT, TOKEN_BUDGET, MAX_OBS_PER_SESSION.
- Other options include AGENTMEMORY_LLM_TIMEOUT_MS (and back-compat OPENAI_TIMEOUT_MS), AGENTMEMORY_ALLOW_AGENT_SDK opt-in for Claude subscription fallback, and FALLBACK_PROVIDERS.
- The grep was meant to reveal real AGENTMEMORY/CONSOLIDAT/AUTO_COMPRESS/INTERVAL/REDIS/provider values, but the returned output was truncated and did not show them, so active values remain unconfirmed.
- Install/verify commands referenced: npx @agentmemory/agentmemory init and npx @agentmemory/agentmemory doctor.

## Concepts
- agentmemory
- environment configuration
- LLM provider detection
- BM25/vector hybrid search
- noop mode
- secret redaction

## Files
- `/Users/davec/.agentmemory/.env`

_Importance: 4 · Confidence: 1_
