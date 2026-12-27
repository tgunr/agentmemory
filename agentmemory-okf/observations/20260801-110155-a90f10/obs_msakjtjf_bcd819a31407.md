---
type: CommandRun
title: Inspected local Ollama model store
description: Listed model blobs by size and checked manifests for small models
resource: agentmemory://observation/obs_msakjtjf_bcd819a31407
tags: ["Ollama model store", "LLM model blobs and manifests", "macOS local model cache", "commandrun"]
timestamp: 2026-08-01T16:11:34.176399+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 4
confidence: 1
---
# Summary

A terminal command inspected the local Ollama model store on macOS, listing weight blobs in ~/.ollama/models/blobs/ sorted by size and checking manifest files for several small models. The user has multiple large models downloaded (7GB-30GB range) and manifests confirm llama3.2 and various qwen3 variants are present. Output was truncated before completing all requested model checks.

## Facts
- Command listed ~/.ollama/models/blobs/ sorted by size, showing blob files from ~7.4GB to ~30GB
- Multiple large model blobs are stored locally (sha256-hashed files owned by user davec, staff group)
- Manifests exist for llama3.2/3b, llama3.2/latest, qwen3/0.6b, qwen3/0.6b-128k, qwen3/1.7b, qwen3/1.7b-128k, qwen3/1.7b-64k, qwen3/14b, qwen3/14b-128k, qwen3/4B
- Manifest files are small (~858-1005 bytes) and located under /Users/davec/.ollama/models/manifests/registry.ollama.ai/library/
- Output was truncated after listing qwen3/4B manifest; qwen2.5-coder results not fully shown

## Concepts
- Ollama model store
- LLM model blobs and manifests
- macOS local model cache

## Files
- `/Users/davec/.ollama/models/blobs/`
- `/Users/davec/.ollama/models/manifests/registry.ollama.ai/library/`

_Importance: 4 · Confidence: 1_
