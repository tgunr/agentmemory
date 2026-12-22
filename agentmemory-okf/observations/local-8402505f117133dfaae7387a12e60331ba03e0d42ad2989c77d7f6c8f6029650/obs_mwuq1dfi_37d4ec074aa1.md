---
type: CommandRun
title: Listed Ollama model manifests for qwen3 and nimble
description: Inspected local Ollama registry manifest directories on /Volumes/AI/ollama
resource: agentmemory://observation/obs_mwuq1dfi_37d4ec074aa1
tags: ["Ollama", "model manifests", "qwen3", "nimble", "local model registry", "commandrun"]
timestamp: 2026-11-24T13:19:24.222115+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 1
confidence: 1
---
# Summary

A terminal command inspected the locally cached Ollama model manifest tags for qwen3 and nimble. qwen3 has multiple size and 128k-context variants plus latest tags, while nimble only exposes latest. This inventory helps identify available model names for pulling or running.

## Facts
- Command listed /Volumes/AI/ollama/.ollama/models/manifests/registry.ollama.ai/library/qwen3/ and .../library/nimble/ using ls with an echo separator.
- qwen3 manifests included: 0.6b, 0.6b-128k, 1.7b, 1.7b-128k, 14b, 14b-128k, 4B, 4b-128k, latest, latest-128k.
- nimble manifests included only latest.
- Command exited with code 0 and no error.

## Concepts
- Ollama
- model manifests
- qwen3
- nimble
- local model registry

## Files
- `/Volumes/AI/ollama/.ollama/models/manifests/registry.ollama.ai/library/qwen3/`
- `/Volumes/AI/ollama/.ollama/models/manifests/registry.ollama.ai/library/nimble/`

_Importance: 1 · Confidence: 1_
