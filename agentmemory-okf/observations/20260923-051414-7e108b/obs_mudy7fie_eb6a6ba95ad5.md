---
type: CommandRun
title: Fetched Kilo Code llms.txt and inventoried model documentation
description: curl downloaded docs to /tmp/kilo_llms.txt; grep found 32,738 lines with model-related entries
resource: agentmemory://observation/obs_mudy7fie_eb6a6ba95ad5
tags: ["LLM provider configuration", "model selection", "AI provider integration", "local model hosting", "DashScope / 阿里云模型Studio", "commandrun"]
timestamp: 2026-09-23T10:16:34.112711+00:00
source: agentmemory
session_id: 20260923_051414_7e108b
importance: 5
confidence: 1
---
# Summary

The agent fetched Kilo Code's full llms.txt documentation and searched for model-related entries to understand supported LLM providers and configuration patterns. The results show Kilo Code integrates with multiple AI providers including local model servers (Ollama, Anaconda Desktop) and Alibaba Cloud DashScope, with specific model ID naming conventions and cache control forwarding.

## Facts
- Downloaded https://kilocode.ai/docs/llms.txt to /tmp/kilo_llms.txt (32,738 lines)
- Documentation covers Model Selection, Auto Model, Custom Models, Model Access Controls, and Local Models
- Supported AI providers include OpenAI, Mixlayer, Ollama, Anaconda Desktop, and Alibaba Cloud Model Studio (DashScope)
- Alibaba DashScope model IDs use prefix `alibaba/` (e.g., `alibaba/qwen-plus`) or `alibaba-cn/` for China-region catalogs
- Kilo forwards provider cache controls for compatible Alibaba/DashScope models
- Relevant docs hosted at kilocode-docs.vercel.app under paths like /ai-providers/*, /gateway/models-and-providers

## Concepts
- LLM provider configuration
- model selection
- AI provider integration
- local model hosting
- DashScope / 阿里云模型Studio

## Files
- `/tmp/kilo_llms.txt`

_Importance: 5 · Confidence: 1_
