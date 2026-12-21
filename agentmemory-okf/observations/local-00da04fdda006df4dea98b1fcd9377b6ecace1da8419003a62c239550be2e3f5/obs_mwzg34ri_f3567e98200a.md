---
type: CommandRun
title: Listed local Ollama models; no default Modelfile
description: Enumerated ~/.ollama/models/manifests/registry.ollama.ai/library/ on macOS host (user davec)
resource: agentmemory://observation/obs_mwzg34ri_f3567e98200a
tags: ["Ollama", "local LLM models", "model manifests", "Modelfile", "Ollama model library", "本地模型管理", "commandrun"]
timestamp: 2026-11-27T20:39:41.022544+00:00
source: agentmemory
session_id: local-00da04fdda006df4dea98b1fcd9377b6ecace1da8419003a62c239550be2e3f5
importance: 3
confidence: 1
---
# Summary

The agent inspected the local Ollama model store to see which models are available, discovering a large library of coding, chat, reasoning, and embedding models (qwen3-coder family, deepseek-r1, codestral, starcoder2, phonon, gemma3, etc.). Notably phonon, gemma3, and starcoder2 are the newest additions, suggesting they are the most recent/models of interest in this session. There is no default ~/.ollama/Modelfile, so model customization must be done via `ollama create` with an explicit Modelfile path or `-f` argument.

## Facts
- Ollama library manifests directory contains ~28 model entries: DeepSeek-R1-Distill-Qwen-14B-Uncensored.i1-IQ1_M-1738611042937, codestral, deepcoder, deepseek-coder-v2, deepseek-r1, devstral, gemma3, gpt-oss, llama3.1, llama3.2, llava, minicpm-v, mistral, mistral-nemo, mxbai-embed-large, nemotron-mini, nimble, nomic-embed-text, phonon, qwen2.5, qwen2.5-coder, qwen3, qwen3-coder, qwen3-coder-python, qwen3-coder-python-Q4_K_M, qwen3-coder-python-Q4_K_S, qwen3-embedding, qwq, starcoder2
- Most recently modified manifests: phonon (Oct 27 02:52), gemma3 (Oct 23 14:58), starcoder2 (Oct 23 14:59) — matching current session date; also nimble (Sep 30), llama3.2/qwen3-embedding (Oct 7)
- ~/.ollama/Modelfile does not exist (output: "no Modelfile")
- Directory owned by davec, mode 0700; extended attributes (@) present on some entries (e.g., minicpm-v, nomic-embed-text, qwen2.5-coder, qwq, DeepSeek-R1-Distill-Qwen-14B-Uncensored...)
- Command exited with code 0 in 299 ms; no errors

## Concepts
- Ollama
- local LLM models
- model manifests
- Modelfile
- Ollama model library
- 本地模型管理

## Files
- `~/.ollama/models/manifests/registry.ollama.ai/library/`
- `~/.ollama/Modelfile`

_Importance: 3 · Confidence: 1_
