---
type: CommandRun
title: HF API search for llama.cpp mirrors via SSH
description: Ran on pve.local to find Hugging Face models/datasets for llama.cpp builds
resource: agentmemory://observation/obs_mtg4n1df_91a2b7bb7e79
tags: ["Hugging Face API", "llama.cpp", "GGUF", "precompiled wheels", "commandrun"]
timestamp: 2026-08-30T18:12:29.998738+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 4
confidence: 1
---
# Summary

Searched Hugging Face model and dataset APIs via SSH on pve.local for llama.cpp-related mirrors. Found candidate datasets for precompiled wheels and GGUF models, informing where to source llama.cpp builds. No errors; results will guide dependency acquisition.

## Facts
- Executed SSH command on pve.local searching Hugging Face API for "llama.cpp"
- Models search returned 10 results including Alittlehammmer/Qwen3.6-35B-A3B-DFlash-GGUF-llama.cpp with 65,910 downloads
- Datasets search returned results including AIencoder/llama-cpp-wheels, h4/llama.cpp, unsloth/precompiled_llama_cpp
- Exit code 0, no errors
- Purpose: identify Hugging Face source/build mirrors for llama.cpp

## Concepts
- Hugging Face API
- llama.cpp
- GGUF
- precompiled wheels

_Importance: 4 · Confidence: 1_
