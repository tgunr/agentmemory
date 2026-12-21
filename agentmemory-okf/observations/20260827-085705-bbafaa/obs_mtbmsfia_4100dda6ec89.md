---
type: CommandRun
title: Retired TurboQuant provider in Hermes config, switched to Ollama-only
description: Modified /Users/davec/.hermes/config.yaml via inline Python script
resource: agentmemory://observation/obs_mtbmsfia_4100dda6ec89
tags: ["YAML configuration migration", "Ollama local LLM server", "TurboQuant retirement", "commandrun"]
timestamp: 2026-08-27T14:41:43.808144+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 7
confidence: 1
---
# Summary

A Python script edited the Hermes YAML config to retire the TurboQuant provider entirely and repurpose the tq* quick commands to ping Ollama model endpoints rather than tearing Ollama down via tq_switch.sh. Ollama is now the single local server. The edit was verified successful with zero remaining tq_switch.sh references and no turboquant block left.

## Facts
- Removed the 'turboquant:' provider block between 'turboquant:' and 'fallback_providers:' using regex substitution
- Replaced tq14/tq27/reset/tq08/tq-stop quick_commands block; tq commands now use curl to Ollama API (127.0.0.1:11434) instead of tq_switch.sh
- Confirmed: tq_switch.sh references dropped to 0; 'turboquant:' no longer present in config
- Exit code 0; script printed "removed turboquant provider block" and "replaced tq* quick_commands"
- Retirement date noted in comments: 2026-08-27

## Concepts
- YAML configuration migration
- Ollama local LLM server
- TurboQuant retirement

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 7 · Confidence: 1_
