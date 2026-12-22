---
type: Error
title: Skill create rejected: description exceeds 60-char limit
description: skill_manage action=create category=mlops skill=local-llm-hermes-serving
resource: agentmemory://observation/obs_mt7a5zaq_e226f5889f58
tags: ["skill_manage create", "Hermes context_length override", "local LLM serving context window underreporting", "config.yaml provider model context_length", "hermes config set slash-key mangling", "error"]
timestamp: 2026-08-24T13:37:16.266040+00:00
source: agentmemory
session_id: 20260824_081514_f7d5e9
importance: 5
confidence: 1
---
# Summary

Attempted to create an MLOps skill documenting how to fix Hermes rejecting local LLM servers that underreport context windows. The creation was rejected because the skill description exceeded the 60-character system-prompt budget. All diagnostic and fix details must move into the skill body, with the description shortened to a single trigger-first sentence ending in a period.

## Facts
- Skill creation failed: description is 101 chars; system-prompt budget is 60 chars (one sentence, trigger first, ends with period)
- Skill index truncates descriptions to 57 chars + '...', destroying routing signal
- Skill name: local-llm-hermes-serving, version 1.0.0, tags: local-llm, turboquant, mlx, hermes, context-length, openai-compatible, serving
- Root cause: local servers often omit context_length on /v1/models; Hermes falls back to OpenAI default 32,768 and rejects models below its 64,000 minimum
- Fix: set model.context_length in config.yaml to max_position_embeddings from model config (not the server's omission)
- Decision rule: max_position_embeddings ≥ 65000 → override context_length; ≤ 32768 → model genuinely cannot satisfy Hermes floor, do not lie
- Hermes session caches the bad 32768 until /reset is issued
- hermes config set mangles dict keys containing '/'; use literal path-id key or ruamel terminal edit
- serve_vlm registers model under both absolute weights path and repo id; both should be registered

## Concepts
- skill_manage create
- Hermes context_length override
- local LLM serving context window underreporting
- config.yaml provider model context_length
- hermes config set slash-key mangling

## Files
- `config.yaml`

_Importance: 5 · Confidence: 1_
