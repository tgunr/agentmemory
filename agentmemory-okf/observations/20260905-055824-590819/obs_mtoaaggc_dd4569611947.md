---
type: CommandRun
title: Inspected local Ollama models and launchd service
description: Checked localhost:11434/api/tags and com.davec.ollama-lan state
resource: agentmemory://observation/obs_mtoaaggc_dd4569611947
tags: ["Ollama API", "local LLM model registry", "GGUF quantization", "launchd service state", "commandrun"]
timestamp: 2026-09-05T11:12:50.120358+00:00
source: agentmemory
session_id: 20260905_055824_590819
importance: 5
confidence: 1
---
# Summary

The agent inspected the local Ollama server to inventory available models and verify the bundled launchd service. This establishes which local LLMs and contexts are available for coding-agent use. The command output was partially truncated, limiting confirmation of the launchd state and a few model metadata fields.

## Facts
- Ran curl -s http://localhost:11434/api/tags and a launchctl query for gui/$(id -u)/com.davec.ollama-lan filtered by state.
- Ollama API returned a JSON model list from localhost:11434.
- hf.co/JonathanColetti/Qwen3.8-27B-Uncensored-GGUF:Q4_K_M is a 27.3B GGUF qwen35 model with 262144 context and capabilities completion and vision, about 17.74 GB, modified 2026-09-03T12:35:46.0086991-05:00.
- qwen3-coder-python:128k is a 30.5B Q4_K_M qwen3moe model with 40960 context and completion capability, about 18.56 GB.
- qwen3:latest-128k is an 8.2B Q4_K_M qwen3 model with 40960 context and completion, tools, and thinking capabilities, about 5.23 GB.
- qwen3:14b-128k is a 14.8B Q4_K_M qwen3 model with 40960 context and completion, tools, and thinking capabilities, about 9.28 GB.
- qwen3:4b-128k is a 4.0B Q4_K_M qwen3 model with 40960 context and completion, tools, and thinking capabilities, about 2.62 GB.
- qwen3:1.7b-128k is a 2.0B Q4_K_M qwen3 model with 40960 context and completion, tools, and thinking capabilities, about 1.36 GB.
- qwen3:0.6b-128k is a 751.63M Q4_K_M qwen3 model with 40960 context and completion, tools, and thinking capabilities, about 522.65 MB.
- satgeze/gemma4-12b-uncensored-1.5m:latest is a 11.9B GGUF gemma4 model with 7556497657 bytes and was listed before the output truncated.
- The tool output was truncated, so the launchd state result and some later model fields were not visible.

## Concepts
- Ollama API
- local LLM model registry
- GGUF quantization
- launchd service state

_Importance: 5 · Confidence: 1_
