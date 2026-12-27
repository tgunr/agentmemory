---
type: CommandRun
title: Hermes agent status on pve.local
description: Checked systemd units, running processes, and full status output
resource: agentmemory://observation/obs_mtkb9ow7_36616eb08ca4
tags: ["Hermes agent", "systemd service", "llamacpp", "commandrun"]
timestamp: 2026-09-02T16:29:09.308871+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 3
confidence: 1
---
# Summary

Hermes agent is running on pve.local with the dashboard service active and multiple isolated serve instances. The agent uses a local qwen2.5-7b model via llamacpp and has several cloud API keys configured, though many providers remain unset.

## Facts
- Only one systemd unit active: hermes-dashboard.service (port 9119)
- Four hermes processes running: main agent (2736987), dashboard (2788039), two isolated serve instances (2792360, 2792942)
- Python 3.11.15, project at /home/davec/.hermes/hermes-agent
- Model: qwen2.5-7b-instruct-q4_k_m GGUF via custom llamacpp provider
- Configured API keys: OpenRouter, OpenAI, Google/Gemini, xAI/Grok, Browser Use
- Missing API keys: DeepSeek, NVIDIA NIM, Z.AI/GLM, Kimi, StepFun, MiniMax, DeepInfra, Firecrawl, Tavily, Keenable

## Concepts
- Hermes agent
- systemd service
- llamacpp

## Files
- `/home/davec/.hermes/hermes-agent`

_Importance: 3 · Confidence: 1_
