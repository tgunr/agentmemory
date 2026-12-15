---
type: CommandRun
title: System Environment Discovery: Ollama and Local LLM Listeners
description: Checking for Ollama installation, running agents, and active local LLM services
resource: agentmemory://observation/obs_muyg6kf4_bce03e50c6ca
tags: ["Ollama", "local LLM inference", "launchd agents", "network listeners", "model manifests", "commandrun"]
timestamp: 2026-10-07T18:35:10.425310+00:00
source: agentmemory
session_id: 0f34d0593386
importance: 4
confidence: 1
---
# Summary

The command investigated the presence of Ollama and other local LLM inference servers. It confirmed Ollama is installed and identified several active Python processes that might be serving LLM endpoints, along with a list of available model manifests.

## Facts
- Ollama is installed at /usr/local/bin/ollama, symlinked to /Applications/Ollama.app/Contents/Resources/ollama
- Active launchd agents include com.davec.ollama-lan.plist and net.polymicro.ollama.plist
- Multiple Python-based listeners are active on ports 5002, 8787, 5017, 50399, 54450, and 5001
- Ollama models include DeepSeek-R1, codegemma, codellama, codeqwen, codestral, and deepseek-coder-v2

## Concepts
- Ollama
- local LLM inference
- launchd agents
- network listeners
- model manifests

## Files
- `/usr/local/bin/ollama`
- `~/.ollama/models/manifests/registry.ollama.ai/library/`

_Importance: 4 · Confidence: 1_
