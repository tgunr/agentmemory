---
type: CommandRun
title: Hermes config.yaml inspection and git comparison
description: Verified config integrity, version status, provider keys, and git diff stat
resource: agentmemory://observation/obs_mt2zo6tq_59a425b8ac0c
tags: ["Hermes configuration", "LLM provider configuration", "API key management", "config versioning", "git diff", "commandrun"]
timestamp: 2026-08-21T13:32:25.353230+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 4
confidence: 1
---
# Summary

The agent ran a diagnostic command on the Hermes configuration file to verify integrity, check for config updates, compare against the git-tracked version, and preview the file header. The config shows a pending version update from 37 to 38, several API keys are set while others remain optional/missing, and the git history reveals substantial recent changes (310 insertions, 327 deletions).

## Facts
- config.yaml has 1112 lines at /Users/davec/.hermes/config.yaml
- Hermes config version is 37, with update to 38 available
- Configured API keys: OPENROUTER_API_KEY, GEMINI_API_KEY, XAI_API_KEY
- Missing optional keys include NOUS_BASE_URL, GOOGLE_API_KEY, GEMINI_BASE_URL, VERTEX_CREDENTIALS_PATH, XAI_BASE_URL, NVIDIA_API_KEY, NVIDIA_BASE_URL, LM_API_KEY, LM_BASE_URL
- Git diff shows 310 insertions, 327 deletions across 637 changed lines
- Default model: upstage/solar-pro4:free, provider: nous, base_url: https://inference-api.nousresearch.com/v1
- ollama-launch provider configured with 20+ models including gemma4:12b-mlx, qwen2.5-coder variants, codestral, dolphin-mistral, and others

## Concepts
- Hermes configuration
- LLM provider configuration
- API key management
- config versioning
- git diff

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
