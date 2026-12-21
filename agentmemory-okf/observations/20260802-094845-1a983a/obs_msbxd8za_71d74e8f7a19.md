---
type: CommandRun
title: Blocked Ollama model scan via Python script
description: Command attempted to list large GGUF model files from Ollama directories
resource: agentmemory://observation/obs_msbxd8za_71d74e8f7a19
tags: ["Ollama models", "GGUF", "manifest", "blob storage", "gateway process restrictions", "commandrun"]
timestamp: 2026-08-02T14:58:08.946879+00:00
source: agentmemory
session_id: 20260802_094845_1a983a
importance: 4
confidence: 1
---
# Summary

A Python script was run to inventory large Ollama GGUF model files by walking manifest directories and matching blob digests, but execution was blocked by the gateway with exit code 1. The system prevented the command because it could affect the gateway lifecycle from within the gateway process itself.

## Facts
- Python one-liner scanned ~/.ollama/models/manifests/registry.ollama.ai and ~/.ollama/models/blobs
- Filter selected blobs larger than 50MB with GGUF magic bytes and mediaType containing 'ollama.image.model'
- Output format: size in GB, relative manifest path, and 12-character digest prefix sorted by size descending
- Command exited with code 1 and was blocked by the gateway
- Error message warns commands cannot restart or stop the gateway from inside the gateway process
- Suggested remediation: run `hermes gateway restart` from a separate shell outside the running gateway

## Concepts
- Ollama models
- GGUF
- manifest
- blob storage
- gateway process restrictions

## Files
- `~/.ollama/models/manifests/registry.ollama.ai`
- `~/.ollama/models/blobs`

_Importance: 4 · Confidence: 1_
