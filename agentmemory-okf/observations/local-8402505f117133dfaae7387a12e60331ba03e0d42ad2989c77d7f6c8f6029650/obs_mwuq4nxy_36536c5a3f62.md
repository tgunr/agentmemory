---
type: CommandRun
title: Grep finds Qwen3 model manifests by content digest
description: Terminal command searched Ollama manifests for hash a8cc1361...
resource: agentmemory://observation/obs_mwuq4nxy_36536c5a3f62
tags: ["Ollama model manifests", "content digest lookup", "Qwen3 14b", "commandrun"]
timestamp: 2026-11-24T13:21:57.814297+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 4
confidence: 1
---
# Summary

A terminal grep command searched the Ollama model manifests directory for a specific SHA256 content digest and located two manifest files corresponding to Qwen3 14b model variants (standard and 128k context). The command completed successfully with exit code 0 in approximately 26 seconds.

## Facts
- Command: grep -rl "a8cc1361f3145dc01f6d77c6c82c9116b9ffe3c97b34716fe20418455876c40e" /Volumes/AI/ollama/.ollama/models/manifests/ 2>/dev/null | head -5
- Found manifest: /Volumes/AI/ollama/.ollama/models/manifests/registry.ollama.ai/library/qwen3/14b-128k
- Found manifest: /Volumes/AI/ollama/.ollama/models/manifests/registry.ollama.ai/library/qwen3/14b
- Exit code: 0, duration: 25798 ms, status: ok, is_error: false

## Concepts
- Ollama model manifests
- content digest lookup
- Qwen3 14b

## Files
- `/Volumes/AI/ollama/.ollama/models/manifests/registry.ollama.ai/library/qwen3/14b-128k`
- `/Volumes/AI/ollama/.ollama/models/manifests/registry.ollama.ai/library/qwen3/14b`

_Importance: 4 · Confidence: 1_
