---
type: CommandRun
title: Inspect local LLM caches: ~/.cache/llama and Ollama blob store
description: Discovery of llama3.2-3b.gguf symlinked into Ollama blobs
resource: agentmemory://observation/obs_msbx1poh_26b5040497b9
tags: ["Ollama blob store", "GGUF model files", "symlinked model cache", "content-addressed storage (sha256)", "local LLM discovery", "commandrun"]
timestamp: 2026-08-02T14:49:10.718616+00:00
source: agentmemory
session_id: 20260802_094845_1a983a
importance: 4
confidence: 1
---
# Summary

The agent probed local model storage locations to locate usable GGUF models. It found that the single cached llama3.2-3b.gguf in ~/.cache/llama is merely a symlink into the Ollama content-addressed blob store, where numerous model blobs of varying sizes reside. This matters for any tooling that needs to resolve local model paths, since the cache directory holds no real weights and downloads/models must be referenced through Ollama's blob hashes or manifests.

## Facts
- ~/.cache/llama/ contains only one entry: llama3.2-3b.gguf, a symlink pointing to /Users/davec/.ollama/models/blobs/sha256-dde5aa3fc5ffc17176b5e8bdc82f587b24b2678c6c66101bf7da77af9f7ccdff
- The symlink is 105 bytes and was created Aug 1 11:12; the cache dir itself is owned by davec (drwxr-xr-x)
- ~/.ollama/models/blobs/ contains many sha256-* blob files of widely varying sizes (from ~31 bytes to ~434 MB), dated Jun 10, Jul 1, Jul 17, and Aug 2024
- Larger blobs (~330 MB, ~339 MB, ~434 MB) are likely full model GGUF weights; many small blobs (kb-sized) are manifests/config/template layers
- ~/.ollama/models/manifests exists (find command was part of the invocation); output was truncated in the listing of blobs
- The command also used `head -40` on blob listing and `head -30` on manifests

## Concepts
- Ollama blob store
- GGUF model files
- symlinked model cache
- content-addressed storage (sha256)
- local LLM discovery

## Files
- `~/.cache/llama/llama3.2-3b.gguf`
- `/Users/davec/.ollama/models/blobs/sha256-dde5aa3fc5ffc17176b5e8bdc82f587b24b2678c6c66101bf7da77af9f7ccdff`
- `~/.ollama/models/blobs/`
- `~/.ollama/models/manifests/`

_Importance: 4 · Confidence: 1_
