---
type: FileRead
title: Viewed skill: local-llm-hermes-serving
description: Skill for fixing Hermes rejecting local LLM due to low context window
resource: agentmemory://observation/obs_mt9uhh23_cb87727ddb3d
tags: ["local LLM serving", "context length underreporting", "Hermes config", "max_position_embeddings", "OpenAI-compatible server", "fileread"]
timestamp: 2026-08-26T08:41:37.176005+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 4
confidence: 1
---
# Summary

Viewed the local-llm-hermes-serving skill, which documents diagnosing and fixing Hermes rejecting a local LLM for a low context window. The core pattern is servers underreporting context length (omitting the field, causing 32768 fallback) vs. genuinely small models; the fix is to declare the true native window from config.json in Hermes config.yaml, with decision rules and edit caveats.

## Facts
- Skill name: local-llm-hermes-serving (version 1.0.0), tags: local-llm, turboquant, mlx, hermes, context-length, openai-compatible, serving
- Root cause: local servers often omit context_length on /v1/models; clients enforcing a floor fall back to OpenAI default 32768 and reject the model
- Authoritative window is model's config.json max_position_embeddings, possibly nested under text_config (e.g. Qwen3.8-27B → 262144)
- Decision rule: max_position_embeddings ≥ 65000 → override context_length to that value; ≤ 32768 → model genuinely too small, do not lie, use a different model
- Fix (Hermes): declare true window in provider block of config.yaml keyed by exact server-registered model id; serve_vlm registers both absolute path and repo id, so register both
- Edit caveats: use YAML-aware tool or hermes config set (not file tools, blocked on security-sensitive config); hermes config set mangles keys with /; running session caches 32768 until /reset

## Concepts
- local LLM serving
- context length underreporting
- Hermes config
- max_position_embeddings
- OpenAI-compatible server

## Files
- `~/.hermes/skills/mlops/local-llm-hermes-serving/SKILL.md`

_Importance: 4 · Confidence: 1_
