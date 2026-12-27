---
type: CommandRun
title: Merged 8B model into turboquant provider and removed redundant turboquant8 provider across three Hermes profiles
description: Python YAML script modified default, develop, and ollama profile configs under /Users/davec/.hermes/profiles
resource: agentmemory://observation/obs_mt9x8sf6_94e3de3588e1
tags: ["YAML configuration editing", "Hermes profiles", "turboquant provider", "model consolidation", "provider deduplication", "commandrun"]
timestamp: 2026-08-26T09:58:50.845611+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

A Python script using PyYAML consolidated the turboquant model list by ensuring qwen3-8b-tq4 was present in the turboquant provider and deleting the now-redundant turboquant8 provider from three Hermes profiles. The changes were verified by reloading each YAML file. This simplifies provider configuration and avoids duplicate model entries.

## Facts
- All three profiles (default, develop, ollama) already contained qwen3-8b-tq4 in the turboquant provider, so no 8B entries were added.
- The redundant turboquant8 provider was deleted from all three profile configs.
- After edit, default turboquant models are qwen3-14b-tq4, Qwen3.8-27B-tq4-g64, and qwen3-8b-tq4; default providers are llamacpp and turboquant.
- develop turboquant models are Qwen3.8-27B-tq4-g64 and qwen3-8b-tq4; develop providers include ollama-launch, apple-fm, llamacpp, and turboquant.
- ollama turboquant models are qwen3-14b-tq4, Qwen3.8-27B-tq4-g64, and qwen3-8b-tq4; ollama providers include apple-fm, llamacpp, macmlx, rapidmlx, and turboquant.
- The command exited with code 0 and YAML was re-read to verify the changes.

## Concepts
- YAML configuration editing
- Hermes profiles
- turboquant provider
- model consolidation
- provider deduplication

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/Users/davec/.hermes/profiles/develop/config.yaml`
- `/Users/davec/.hermes/profiles/ollama/config.yaml`

_Importance: 5 · Confidence: 1_
