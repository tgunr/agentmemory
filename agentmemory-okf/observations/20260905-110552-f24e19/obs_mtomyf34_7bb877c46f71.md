---
type: subagent
title: Skill viewed: ml-model-storage (ML model cache relocation)
description: Viewed skill definition for relocating or locating local ML model caches on macOS
resource: agentmemory://observation/obs_mtomyf34_7bb877c46f71
tags: ["ML model cache relocation", "Hugging Face cache", "Ollama models", "content deduplication", "environment variables", "rsync", "subagent"]
timestamp: 2026-09-05T17:07:23.484954+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 4
confidence: 1
---
# Summary

The agent viewed the ml-model-storage skill, which documents how to find and relocate local ML model caches on macOS. It covers cache locations for Hugging Face, Ollama, LM Studio, and ComfyUI, and prescribes a dedupe-before-copy workflow using content hashing and rsync, with environment variable persistence via dotfiles and launchctl. This matters because models are multi-GB and re-copying existing blobs wastes time and disk space.

## Facts
- Skill name: ml-model-storage, category: mlops, path: mlops/ml-model-storage/SKILL.md
- Full skill file path: /Users/davec/.hermes/skills/mlops/ml-model-storage/SKILL.md
- Hugging Face cache base is HF_HOME, defaulting to ~/.cache/huggingface; models live in <HF_HOME>/hub
- Ollama models: ~/.ollama/models or OLLAMA_MODELS; LM Studio: ~/.cache/lm-studio/models; ComfyUI: models/ under ComfyUI dir
- Relocation workflow: verify destination volume type, inventory with huggingface_hub.scan_cache_dir, dedupe by content hash (shasum -a 256 on .safetensors/.gguf), rsync -av missing repos, set env vars in dotfiles plus launchctl setenv for Finder-launched apps
- References file: references/huggingface-cache.md (verified HF cache relocation recipe)
- Readiness status: available; no setup needed; no missing credentials or commands

## Concepts
- ML model cache relocation
- Hugging Face cache
- Ollama models
- content deduplication
- environment variables
- rsync

## Files
- `/Users/davec/.hermes/skills/mlops/ml-model-storage/SKILL.md`

_Importance: 4 · Confidence: 1_
