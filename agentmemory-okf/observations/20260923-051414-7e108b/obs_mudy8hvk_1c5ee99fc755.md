---
type: FileRead
title: Model Selection Guide documentation
description: Read lines 10059-10102+ from /tmp/kilo_llms.txt
resource: agentmemory://observation/obs_mudy8hvk_1c5ee99fc755
tags: ["Model routing", "kilo.jsonc configuration", "Kilo Gateway", "Local inference", "Selección de modelos", "fileread"]
timestamp: 2026-09-23T10:17:23.835928+00:00
source: agentmemory
session_id: 20260923_051414_7e108b
importance: 5
confidence: 1
---
# Summary

Read the Model Selection Guide from /tmp/kilo_llms.txt, which documents how Kilo Code routes different tasks to different AI models and how to configure them in kilo.jsonc. The guide emphasizes using a real-time leaderboard instead of static model recommendations, and explains fallback logic for small models and local inference setup.

## Facts
- Document covers AI model selection and routing for Kilo Code
- Five configurable model types: main, small, subagent, autocomplete, compaction
- Main model configured via `model` key in kilo.jsonc; used for coding, chat, reasoning, todo generation, context compaction
- Small model configured via `small_model` key; fallback logic: provider variant → kilo-auto/small → main model
- Subagent model configured via `subagent_model` key; inherits parent agent model if unset
- Compaction model set via `agent.compaction.model` in kilo.jsonc; defaults to current session model
- Local/private inference: set main model to non-kilo-auto provider (Ollama, LM Studio, BYOK), explicitly set small_model, leave subagent_model unset
- Logging out of Kilo Gateway ensures no inference goes through it
- Live model leaderboard available at kilo.ai/models

## Concepts
- Model routing
- kilo.jsonc configuration
- Kilo Gateway
- Local inference
- Selección de modelos

## Files
- `/tmp/kilo_llms.txt`

_Importance: 5 · Confidence: 1_
