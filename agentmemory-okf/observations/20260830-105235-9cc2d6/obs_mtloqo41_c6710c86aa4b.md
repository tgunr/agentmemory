---
type: CommandRun
title: Listed quick_commands in root Hermes config
description: Inspection of /Users/davec/.hermes/config.yaml quick_commands section
resource: agentmemory://observation/obs_mtloqo41_c6710c86aa4b
tags: ["Hermes quick_commands", "YAML config inspection", "model switching", "commandrun"]
timestamp: 2026-09-03T15:34:02.637569+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 2
confidence: 1
---
# Summary

Inspected the quick_commands block of the root Hermes config to inventory available shortcuts. The config exposes roughly 25 exec-type commands spanning model selection/switching, session and project management, and system utilities like mini suspend/restore and ollama model switching.

## Facts
- Config path: /Users/davec/.hermes/config.yaml
- All quick_commands are type=exec
- Model/selection commands: route, classify, optimize, model-switch, coding, general, research, apply, apply-show
- Session commands: session-transfer, session-merge, session-move
- Project commands: project-list, project-stats, project-detect
- Utility commands: action, am, llamacpp-swap, tq14, tq8, tq27, reset, tq-stop, mini-suspend, mini-restore
- Model-switch commands invoke scripts under ~/.hermes/skills/autonomous-ai-agents/model-switch/
- Ollama switch targets: qwen3:14b, qwen3:latest-128k, qwen3.6:27b-mlx
- am command passes all args ($@); action passes single arg ($1)

## Concepts
- Hermes quick_commands
- YAML config inspection
- model switching

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 2 · Confidence: 1_
