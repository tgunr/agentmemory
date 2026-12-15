---
type: file_edit
title: Configure auxiliary models and local Apple FM provider
description: Updating kilo.jsonc with specialized model routing
resource: agentmemory://observation/obs_mujtg84r_19c9a9a2d44b
tags: ["auxiliary models", "local LLM provider", "model compaction", "Apple FM", "VRAM contention", "openai-compatible API", "file_edit"]
timestamp: 2026-09-27T12:50:03.433133+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 7
confidence: 1
---
# Summary

The user updated the kilo configuration to implement an auxiliary model architecture. This setup offloads specific tasks like commit message generation and context compaction to smaller or local models (Apple FM) to optimize cost and VRAM usage.

## Facts
- Added 'small_model' configuration using kilo/kilo-auto/small
- Configured a specific prompt for 'commit_message' generation
- Set up 'apple-fm' provider using @ai-sdk/openai-compatible pointing to localhost:8001
- Mapped 'agent.compaction' to use the 'apple-fm/system' model
- Apple FM is identified as a local launchd daemon running on the Neural Engine to avoid VRAM contention

## Concepts
- auxiliary models
- local LLM provider
- model compaction
- Apple FM
- VRAM contention
- openai-compatible API

## Files
- `/Users/davec/.config/kilo/kilo.jsonc`

_Importance: 7 · Confidence: 1_
