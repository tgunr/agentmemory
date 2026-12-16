---
type: discovery
title: Discovery of AI Model Storage and Directory Structure
description: Scanning /Volumes/AI and ~/.ollama for model files and configurations
resource: agentmemory://observation/obs_mtsp1i9f_c1432233e1e6
tags: ["GGUF", "quantization", "Ollama", "LMStudio", "CoreML", "symlink", "discovery"]
timestamp: 2026-09-08T13:16:51.498316+00:00
source: agentmemory
session_id: 20260908_080657_4397c7
importance: 5
confidence: 1
---
# Summary

The agent performed a broad scan of the filesystem to locate AI models, specifically looking for GGUF files and various model storage locations like Ollama, LMStudio, and MacMLX. This establishes the environment's model repository structure and existing quantized assets.

## Facts
- /Volumes/AI/models/macmlx/ contains various quantized Qwen3 and Llama models (e.g., Qwen3-32B-4bit, llama-3.2-1b-tq3).
- /Volumes/AI/ollama/ contains an .ollama directory and logs.
- /Volumes/AI/LMStudio/ contains config-presets, conversations, and a hub directory.
- /Volumes/AI/hf-diffusion-models/ contains CoreML compiled Stable Diffusion models.
- ~/.ollama/ models and logs are symlinked to /Volumes/AI/ollama/.ollama/.
- The user has multiple quantized model formats across different directories.

## Concepts
- GGUF
- quantization
- Ollama
- LMStudio
- CoreML
- symlink

## Files
- `/Volumes/AI/models/macmlx/`
- `/Volumes/AI/ollama/`
- `/Volumes/AI/LMStudio/`
- `/Volumes/AI/hf-diffusion-models/`
- `~/.ollama/`

_Importance: 5 · Confidence: 1_
