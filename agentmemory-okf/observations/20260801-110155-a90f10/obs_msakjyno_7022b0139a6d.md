---
type: FileRead
title: Read Ollama model manifest for llama3.2 3b
description: Local model storage inspection
resource: agentmemory://observation/obs_msakjyno_7022b0139a6d
tags: ["Ollama models", "model manifest", "container image format", "layers", "fileread"]
timestamp: 2026-08-01T16:11:40.974011+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 5
confidence: 1
---
# Summary

The agent read an Ollama model manifest file for llama3.2 3b from the local Ollama models directory. The manifest uses a Docker-compatible image format (schema version 2) describing layered artifacts including a ~2 GB model layer, template, licenses, and params. This reveals how Ollama stores model artifacts locally as layered manifests with content-addressable digests.

## Facts
- Path read: /Users/davec/.ollama/models/manifests/registry.ollama.ai/library/llama3.2/3b
- Manifest schema version: 2, media type: application/vnd.docker.distribution.manifest.v2+json
- Layers include: model (~2.0 GB, digest sha256:dde5aa3fc5ffc17176b5e8bdc82f587b24b2678c6c66101bf7da77af9f7ccdff), template, two licenses, and params
- File size: 1005 bytes, not truncated, not binary

## Concepts
- Ollama models
- model manifest
- container image format
- layers

## Files
- `/Users/davec/.ollama/models/manifests/registry.ollama.ai/library/llama3.2/3b`

_Importance: 5 · Confidence: 1_
