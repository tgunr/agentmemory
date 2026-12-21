---
type: Search
title: AgentMemory Ollama config and compression failure recovery
description: session_search found a prior session about AgentMemory failure recovery
resource: agentmemory://observation/obs_mxmsp8m3_5777a6d3befe
tags: ["agentmemory", "Ollama", "OpenAI-compatible local endpoint", "mem::compress failures", "memory dreaming and compression", "configuration recovery", "search"]
timestamp: 2026-12-14T04:51:29.883512+00:00
source: agentmemory
session_id: 20261213_224130_0a0dcb
importance: 4
confidence: 1
---
# Summary

A session search surfaced a prior AgentMemory recovery discussion explaining that the local Ollama route was configured but compression was failing at a high rate. The key details are model and embedding settings, high mem::compress failure counts, and a later correction about available Ollama models. This is relevant for diagnosing AgentMemory compression and memory dreaming behavior.

## Facts
- session_search query was "summarize model agentmemory OPENAI_MODEL" with limit 5, sort newest, mode discover and detail adaptive.
- Result session local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650, titled "Agentmemory failure recovery", from November 23, 2026 07:22 AM, source local, model kilo-auto/free.
- Prior configuration listed OPENAI_BASE_URL=http://127.0.0.1:11434/v1, OPENAI_MODEL=llama3.2:3b, an embedding model setting of qwen3-embedding:latest with dims 4096, AGENTMEMORY_AUTO_COMPRESS=true, AGENTMEMORY_INJECT_CONTEXT=true, GRAPH_EXTRACTION_ENABLED=true, and CONSOLIDATION_ENABLED=true.
- AgentMemory was reported live with 10,059 sessions and healthy status.
- mem::compress had 55,852 calls with 29,547 failures, about 53 percent failure rate, and about 29.7 seconds average latency.
- One message initially said Ollama only had phonon:latest pulled and llama3.2:3b was unavailable; a later message corrected this by stating both llama3.2:3b and qwen3-embedding:latest were already pulled.
- Heap pressure was reported at 94 percent RSS with 170mb usage.
- An observations API call used bearer authorization against http://127.0.0.1:3111/agentmemory/observations?sessionId=cb731076e754; the token value is redacted. Tool output was truncated after starting to list stored observations.

## Concepts
- agentmemory
- Ollama
- OpenAI-compatible local endpoint
- mem::compress failures
- memory dreaming and compression
- configuration recovery

_Importance: 4 · Confidence: 1_
