---
type: FileRead
title: Viewed model-selection-routing skill template
description: skill_view retrieved references/router-template.md
resource: agentmemory://observation/obs_mt2zsn0d_bf315689ab01
tags: ["model routing", "prompt-time routing", "LLM provider selection", "cost-aware model selection", "fileread"]
timestamp: 2026-08-21T13:35:52.953864+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 3
confidence: 1
---
# Summary

The skill_view tool retrieved the model-selection-routing reference template, which provides a prompt-time router for explicit LLM model selection. The template categorizes tasks by type and maps them to preferred providers and models, with operator guidance to honor explicit user requests and apply routing manually in Hermes without changing config.yaml.

## Facts
- Template defines prompt-time model routing with TASK_TYPE: cheap | general | code | research
- Supported providers: kilocode, nous, openrouter, ollama-launch
- Cheap tasks prefer ollama-launch with models north-mini-code-1.0:mlx-nvfp4, qwen3.6:27b-mlx, gemma4:12b-mlx, qwen2.5-coder:14b
- General tasks prefer nous; code tasks prefer kilocode/kilo-auto; research tasks prefer long-context capable models
- Operator notes: explicit user requests override routing; apply manually via /model in Hermes; does not modify config.yaml defaults
- Source file: /Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/references/router-template.md

## Concepts
- model routing
- prompt-time routing
- LLM provider selection
- cost-aware model selection

## Files
- `references/router-template.md`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/references/router-template.md`

_Importance: 3 · Confidence: 1_
