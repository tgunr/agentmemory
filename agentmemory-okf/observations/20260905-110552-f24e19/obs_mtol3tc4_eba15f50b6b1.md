---
type: CommandRun
title: List AI models directory contents
description: Terminal command: find /Volumes/AI/models -maxdepth 2
resource: agentmemory://observation/obs_mtol3tc4_eba15f50b6b1
tags: ["MLX quantized models", "AI model directory structure", "model templates", "commandrun"]
timestamp: 2026-09-05T16:15:35.988137+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 3
confidence: 1
---
# Summary

A find command listed the top-level structure of /Volumes/AI/models, revealing MLX quantized models (Qwen3, Qwen3.5, llama-3.2), model templates, test directories, and supporting configuration files. This establishes the local AI model repository layout used for model management and template generation.

## Facts
- Directory /Volumes/AI/models contains subdirectories: ModelTests, ModelTemplate, macmlx, templates
- macmlx/ contains MLX quantized models: llama-3.2-1b-tq3, qwen2.5-0.5b-tq3, Qwen3-0.6B/1.7B/4B/8B/14B/32B-4bit, Qwen3.5-9B-MLX-4bit
- ModelTemplate/ contains llama_template.json, generate_model_template.py, generate_model_template.md
- templates/ contains config.yaml, model_lookup.py, sample_models.txt, test.py, requirements.txt, README.md, EXAMPLES.md
- Root files include sarah.modelfile, sara.modelfile, sarah.json
- Command exit code was 0 with no error

## Concepts
- MLX quantized models
- AI model directory structure
- model templates

## Files
- `/Volumes/AI/models`

_Importance: 3 · Confidence: 1_
