---
type: Error
title: Skill creation rejected: description exceeds 60-char budget
description: skill_manage action=create category=mlops
resource: agentmemory://observation/obs_mt7a55qo_560a7a1ab083
tags: ["skill_manage", "local LLM serving", "context-length underreporting", "Hermes config.yaml", "TurboQuant-MLX", "error"]
timestamp: 2026-08-24T13:36:37.960154+00:00
source: agentmemory
session_id: 20260824_081514_f7d5e9
importance: 4
confidence: 1
---
# Summary

The agent tried to register an mlops skill for wiring local LLM servers (TurboQuant-MLX, MacMLX, llama.cpp, Ollama) into Hermes and fixing the context-length underreporting trap, but skill_manage rejected the create because the description was 251 characters, exceeding the 60-character system-prompt budget. The error requires a one-sentence description starting with the trigger and ending with a period, with all detail moved into the skill body.

## Facts
- Tool skill_manage called with action create, category mlops, content about local LLM → Hermes serving
- Error returned: description field is 251 chars; new skills must fit a 60-char system-prompt budget
- Description constraint: one sentence, trigger first, ends with a period
- Skill index truncates descriptions over 57 chars to 57 chars + '...', destroying routing signal
- Skill body covers context-length underreporting: Hermes 64K floor vs OpenAI default 32768, diagnose via /v1/models and max_position_embeddings
- Fix: set context_length to true max_position_embeddings in config.yaml provider block, then /reset the Hermes session

## Concepts
- skill_manage
- local LLM serving
- context-length underreporting
- Hermes config.yaml
- TurboQuant-MLX

_Importance: 4 · Confidence: 1_
