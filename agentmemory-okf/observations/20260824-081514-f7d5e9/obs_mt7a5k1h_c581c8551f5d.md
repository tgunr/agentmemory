---
type: CommandRun
title: Skill create rejected: description exceeds 60-char budget
description: skill_manage action=create, category=mlops, skill local-llm-hermes-serving v1.0.0
resource: agentmemory://observation/obs_mt7a5k1h_c581c8551f5d
tags: ["skill creation", "Hermes config context_length override", "local LLM serving context window", "TurboQuant-MLX", "mlops", "hermes config set", "commandrun"]
timestamp: 2026-08-24T13:36:56.493760+00:00
source: agentmemory
session_id: 20260824_081514_f7d5e9
importance: 5
confidence: 1
---
# Summary

The user attempted to create an mlops skill named local-llm-hermes-serving to document how to fix Hermes rejecting local LLM servers that underreport their context window. The creation was rejected because the skill description (118 chars) exceeds the 60-character system-prompt budget. The skill body contains detailed diagnosis steps (curl /v1/models, read config.json max_position_embeddings), a critical decision rule about not lying about real hardware limits, the Hermes config.yaml override pattern keyed by exact model ids including absolute paths, and the requirement to /reset the session after editing.

## Facts
- Skill creation failed with error: description is 118 chars, must fit 60-char system-prompt budget (one sentence, trigger first, ends with period).
- Skill index truncates longer descriptions to 57 chars + '...', destroying routing signal.
- Skill targets Hermes rejecting local LLM at agent_init with "context window of 32,768 tokens, below the minimum 64,000 required".
- Root cause: local servers (TurboQuant-MLX serve/serve_vlm, MacMLX, llama.cpp, Ollama) often omit context_length on /v1/models; client falls back to OpenAI default 32768.
- Fix: override context_length to max_position_embeddings from model config.json in provider block of config.yaml, keyed by exact registered model id(s), then /reset Hermes session.
- Decision rule: max_position_embeddings ≥ 65000 → override; ≤ 32768 → genuinely too small, do not lie, use different model.
- config.yaml edits blocked on file tools for security-sensitive config; hermes config set mangles dict keys containing '/', use terminal ruamel edit or literal path-id key.

## Concepts
- skill creation
- Hermes config context_length override
- local LLM serving context window
- TurboQuant-MLX
- mlops
- hermes config set

## Files
- `config.yaml`

_Importance: 5 · Confidence: 1_
