---
type: FileRead
title: Read model selection router script
description: Inspecting router.py implementation and logic
resource: agentmemory://observation/obs_mxnqa5gi_375e067417c0
tags: ["model routing", "dynamic model selection", "Ollama API integration", "environment variable injection", "difficulty signaling", "fileread"]
timestamp: 2026-12-14T20:31:32.898322+00:00
source: agentmemory
session_id: local-50f9135d7eb99ad6483062ef312470c39b5d1e86df0aa25bdf02ae0ed2d224b6
importance: 6
confidence: 1
---
# Summary

The user inspected the implementation of the prompt-time router. The script is designed to optimize costs and performance by selecting the most appropriate model tier based on request complexity and available local/hosted models.

## Facts
- The router classifies requests to suggest efficient model paths (Kilo/Nous/Ollama).
- It uses a models.yaml registry and overlays live metadata from the Ollama API.
- Routing is based on difficulty signals: multi-file, architect, debug, comprehensive, and long prompts.
- The script manually loads environment variables from $HERMES_HOME/.env since standalone processes may not inherit the shell environment.
- It implements a three-tier escalation system based on task complexity.

## Concepts
- model routing
- dynamic model selection
- Ollama API integration
- environment variable injection
- difficulty signaling

## Files
- `/Users/davec/.hermes/shared-skills/autonomous-ai-agents/model-selection-routing/scripts/router.py`

_Importance: 6 · Confidence: 1_
