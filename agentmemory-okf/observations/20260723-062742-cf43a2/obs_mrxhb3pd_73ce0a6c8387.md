---
type: FileRead
title: Read Apple FM Compression Backend Reference
description: Documentation for optimizing Hermes session summarization
resource: agentmemory://observation/obs_mrxhb3pd_73ce0a6c8387
tags: ["Apple Foundation Models", "session summarization", "Neural Engine", "compression backend", "Hermes configuration", "VRAM contention", "fileread"]
timestamp: 2026-07-23T12:19:48.477204+00:00
source: agentmemory
session_id: 20260723_062742_cf43a2
importance: 5
confidence: 1
---
# Summary

The user retrieved technical documentation regarding the use of Apple Foundation Models as a compression backend for the Hermes system. This information is critical for optimizing summarization performance on Apple Silicon by leveraging the Neural Engine.

## Facts
- Apple Foundation Models (AFM) via `fm serve` run on the Neural Engine, avoiding GPU/VRAM contention.
- AFM is significantly faster than local Ollama models on Apple Silicon (e.g., 4s vs 9s for short prompts).
- Hermes requires two distinct configuration sections for compression: top-level `compression` and `auxiliary.compression`.
- The `auxiliary.compression` section must explicitly define `base_url` (http://localhost:8001/v1) as it does not inherit from the main provider block.
- AFM is recommended for auxiliary tasks like summarization and title generation, but is unreliable for tool calling in agent loops.

## Concepts
- Apple Foundation Models
- session summarization
- Neural Engine
- compression backend
- Hermes configuration
- VRAM contention

## Files
- `references/apple-fm-compression-backend.md`

_Importance: 5 · Confidence: 1_
