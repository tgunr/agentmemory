---
type: FileRead
title: Read Hugging Face cache relocation recipe
description: Reference guide for moving ML model storage
resource: agentmemory://observation/obs_mtsppeaa_5d2e3e2d938d
tags: ["Hugging Face cache", "HF_HOME", "model storage relocation", "macOS launchd/launchctl", "MLOps", "fileread"]
timestamp: 2026-09-08T13:35:25.901175+00:00
source: agentmemory
session_id: 20260908_080657_4397c7
importance: 5
confidence: 1
---
# Summary

The user retrieved a technical reference guide for relocating Hugging Face model caches to external volumes. This guide covers environment variable configuration, deduplication via SHA256, authentication token migration, and macOS-specific persistence via LaunchAgents.

## Facts
- HF_HOME is the primary environment variable for controlling cache location.
- Relocation requires moving both the model files and auth tokens (token and stored_tokens).
- GUI-launched apps on macOS require 'launchctl setenv' or a LaunchAgent to recognize new HF_HOME.
- Verification of token validity should be done via 'curl' against the '/api/whoami-v2' endpoint.
- Use 'huggingface_hub.scan_cache_dir' to manage inventory and 'hf_hub_download' to verify offline resolution.

## Concepts
- Hugging Face cache
- HF_HOME
- model storage relocation
- macOS launchd/launchctl
- MLOps

## Files
- `references/huggingface-cache.md`

_Importance: 5 · Confidence: 1_
