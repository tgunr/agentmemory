---
type: CommandRun
title: List Ollama model manifests
description: Discovered installed Ollama models in local and external volumes
resource: agentmemory://observation/obs_mwuq1a6j_df1f34c6a2c7
tags: ["Ollama", "LLM model registry", "local language models", "model manifests", "commandrun"]
timestamp: 2026-11-24T13:19:20.011562+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 3
confidence: 1
---
# Summary

A terminal command enumerated Ollama model manifests from two storage locations (home directory and external AI volume). Both paths returned identical lists of 27 models, confirming the local LLM inventory is available from both locations. This establishes the set of locally runnable models for the coding agent.

## Facts
- Command listed manifest files in ~/.ollama/models/manifests/registry.ollama.ai/library/ and /Volumes/AI/ollama/.ollama/models/manifests/registry.ollama.ai/library/
- 27 unique model manifests found; output duplicated because both paths exist and contain identical models
- Models include deepseek-r1, qwen3, qwen2.5-coder, llama3.1, llama3.2, gemma3, mistral, codestral, gpt-oss, nemotron-mini, nomic-embed-text, starcoder2, and others
- Command completed successfully with exit code 0 and no error after 1851ms

## Concepts
- Ollama
- LLM model registry
- local language models
- model manifests

## Files
- `~/.ollama/models/manifests/registry.ollama.ai/library/`
- `/Volumes/AI/ollama/.ollama/models/manifests/registry.ollama.ai/library/`

_Importance: 3 · Confidence: 1_
