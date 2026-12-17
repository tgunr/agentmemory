---
type: FileRead
title: Read models.yaml configuration
description: Examining the single source of truth for model routing and provider metadata
resource: agentmemory://observation/obs_muuvqdx2_570b0d3d80b7
tags: ["model routing", "provider metadata", "task-based prioritization", "YAML configuration", "fileread"]
timestamp: 2026-10-05T06:39:24.660683+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 7
confidence: 1
---
# Summary

The agent read the central configuration file used for model selection and routing. This file maps specific model IDs to providers and task categories, allowing the system to dynamically select the best available model based on task type and provider priority.

## Facts
- The file serves as the single source of truth for both prompt-time routing (/route) and the /model-switch actuator.
- Providers defined: ollama-launch, kilocode, nous, and openrouter.
- Includes provider connection metadata (base_url, auth type) and per-task priority lists (cheap, code, research, general).
- Provider preference order is: ollama-launch > kilocode > nous > openrouter.
- Supports environment variable interpolation for API keys (e.g., ${KILOCODE_API_KEY}).

## Concepts
- model routing
- provider metadata
- task-based prioritization
- YAML configuration

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/models.yaml`

_Importance: 7 · Confidence: 1_
