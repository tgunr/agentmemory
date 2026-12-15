---
type: CommandRun
title: Verify Ollama model manifests and blob storage
description: Inspecting SMB and local Ollama model directories
resource: agentmemory://observation/obs_muyg80si_b08639a57b87
tags: ["Ollama model storage", "SMB mount verification", "model manifests", "blob storage", "commandrun"]
timestamp: 2026-10-07T18:36:18.300673+00:00
source: agentmemory
session_id: 0f34d0593386
importance: 4
confidence: 1
---
# Summary

The command checks for the existence of specific Ollama model manifests on both a local path and an SMB mount. It confirms that llama3.2 is present in both locations and verifies the accessibility and size of the blob storage on the SMB volume.

## Facts
- SMB directory /Volumes/AI/ollama/.ollama/models/manifests/registry.ollama.ai/library/llama3.2/ contains 'latest' tag.
- Local directory /Users/davec/.ollama/models/manifests/registry.ollama.ai/library/llama3.2/ contains 'latest' tag.
- qwen3-embedding manifest was not found on the SMB volume.
- SMB blobs directory is readable and contains 336 files.

## Concepts
- Ollama model storage
- SMB mount verification
- model manifests
- blob storage

## Files
- `/Volumes/AI/ollama/.ollama/models/manifests/registry.ollama.ai/library/llama3.2/latest`
- `/Users/davec/.ollama/models/manifests/registry.ollama.ai/library/llama3.2/latest`
- `/Volumes/AI/ollama/.ollama/models/blobs`

_Importance: 4 · Confidence: 1_
