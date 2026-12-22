---
type: FileRead
title: Read Ollama model-switch config in Hermes config.yaml
description: Lines 655-666 of /Users/davec/.hermes/config.yaml (truncated, 1126 total lines)
resource: agentmemory://observation/obs_mtbmu6j4_8c22b53bc589
tags: ["Ollama model switching", "Hermes config YAML", "exec command configuration", "fileread"]
timestamp: 2026-08-27T14:43:05.486184+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 4
confidence: 1
---
# Summary

Read a section of the Hermes config YAML showing retired TurboQuant scripts replaced by Ollama model-selection commands. The config now curls a local Ollama server to select between qwen3:14b and qwen3:latest-128k models. Output was truncated and more lines remain at offset 667.

## Facts
- File: /Users/davec/.hermes/config.yaml, 26361 bytes, 1126 total lines
- Lines 655-666 show exec commands that call bash ~/.hermes/scripts/swap-llamacpp-model.sh and curl against local Ollama at 127.0.0.1:11434
- Comment at line 657-658: TurboQuant retired 2026-08-27 — now switch the single Ollama server between local sizes without tearing Ollama down
- tq14 selects qwen3:14b; tq8 selects qwen3:latest-128k via POST /api/generate
- tq27 entry starts at line 665 but command is cut off; hint says use offset=667 to continue
- Read was truncated with limit=12, offset=655

## Concepts
- Ollama model switching
- Hermes config YAML
- exec command configuration

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
