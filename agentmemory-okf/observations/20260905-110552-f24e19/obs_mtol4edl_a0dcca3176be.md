---
type: discovery
title: HuggingFace hub cache contains four AI models
description: Local model inventory on user's machine
resource: agentmemory://observation/obs_mtol4edl_a0dcca3176be
tags: ["HuggingFace Hub cache", "MLX quantized models", "Apple Silicon MLX", "safetensors format", "discovery"]
timestamp: 2026-09-05T16:16:03.225176+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 3
confidence: 1
---
# Summary

A terminal listing of the HuggingFace model cache revealed four locally downloaded models: HTDemucs for audio source separation, BAAI's BGE-small English embedding model, and two Apple Silicon MLX-quantized Qwen3.5 models (4B and 9B). This establishes what models are available locally for inference without network re-downloads, and the presence of video_preprocessor_config.json in the Qwen models suggests multimodal capability.

## Facts
- Cache directory ~/.cache/huggingface/hub/ contains four model directories
- HTDemucs by adefossez cached at snapshot cbc8a9b1a87023b7fd74e7b3412e6321c0eab003 with 955717e8.safetensors and htdemucs.yaml
- BAAI bge-small-en-v1.5 embedding model cached at snapshot 5c38ec7c405ec4b44b94cc5a9bb96e735b38267a
- Qwen3.5-4B-MLX-4bit cached at snapshot 32f3e8ecf65426fc3306969496342d504bfa13f3
- Qwen3.5-9B-4bit MLX cached at snapshot 8b2b98c00a6b4d291155e4890773ca8f769aee53 split across model-00001-of-00002 and model-00002-of-00002 safetensors

## Concepts
- HuggingFace Hub cache
- MLX quantized models
- Apple Silicon MLX
- safetensors format

## Files
- `~/.cache/huggingface/hub/`

_Importance: 3 · Confidence: 1_
