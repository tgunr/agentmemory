---
type: FileRead
title: Read Model Selection Routing Configuration
description: Inspecting models.yaml for routing and provider metadata
resource: agentmemory://observation/obs_mx842lma_d47345ebf00b
tags: ["model routing", "provider metadata", "task priority lists", "LLM orchestration", "fileread"]
timestamp: 2026-12-03T22:13:16.402769+00:00
source: agentmemory
session_id: local-227287bb3c31dc937d851072a3c5aa92fb5ee9a921f912e5e8e136e39d98c070
importance: 7
confidence: 1
---
# Summary

The agent read the central configuration file used by the model selection and routing system. This file defines how different LLM providers and their specific model IDs are prioritized based on task types like 'code', 'research', or 'cheap'.

## Facts
- The file serves as a single source of truth for prompt-time routing (/route) and the /model-switch actuator.
- Provides connection metadata for providers: ollama-launch, kilocode, nous, and openrouter.
- Defines per-task priority lists (cheap, code, research, general) for each provider.
- Models are mapped to tiers and capabilities, with routing prioritizing the first available entry in the lists.

## Concepts
- model routing
- provider metadata
- task priority lists
- LLM orchestration

## Files
- `/Users/davec/.hermes/shared-skills/autonomous-ai-agents/model-selection-routing/models.yaml`

_Importance: 7 · Confidence: 1_
