---
type: discovery
title: HuggingFace Credentials Discovery in Apple Notes
description: Retrieved stored API tokens from observation history via git show
resource: agentmemory://observation/obs_mxopm3dr_9beda8a713a8
tags: ["API Token Management", "Environment Variables", "Credential Synchronization", "HuggingFace", "discovery"]
timestamp: 2026-12-15T13:00:36.639359+00:00
source: agentmemory
session_id: local-b5638df83c78941e7d4c4826bf561a957247b34442893dff4b2a7f7099da742e
importance: 5
confidence: 1
---
# Summary

The agent inspected a historical observation to identify stored HuggingFace credentials. The discovery revealed how API tokens are synchronized between Apple Notes and the local shell environment (keys.zsh).

## Facts
- HUGGINGFACE_MISTRAL_TOKEN is active (redacted)
- HUGGINGFACE_CSM_TOKEN is expired (401 error)
- An additional Flux token is present
- Apple Notes act as a synchronization index for keys.zsh environment variables

## Concepts
- API Token Management
- Environment Variables
- Credential Synchronization
- HuggingFace

## Files
- `agentmemory-okf/observations/20260813-060234-69d0f6/obs_mt2xxaj9_8e4cc376d606.md`
- `keys.zsh`

_Importance: 5 · Confidence: 1_
