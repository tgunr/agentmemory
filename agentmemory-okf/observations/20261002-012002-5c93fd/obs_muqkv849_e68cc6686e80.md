---
type: FileRead
title: Read Hermes Configuration File
description: Inspecting custom commands and skill scripts in config.yaml
resource: agentmemory://observation/obs_muqkv849_e68cc6686e80
tags: ["shell command automation", "token auditing", "Ollama model switching", "YAML configuration", "fileread"]
timestamp: 2026-10-02T06:24:09.943161+00:00
source: agentmemory
session_id: 20261002_012002_5c93fd
importance: 3
confidence: 1
---
# Summary

The agent read a portion of the Hermes configuration file to identify available shell commands and automation scripts. This provides insight into the local development environment's tooling, specifically regarding model management and token auditing.

## Facts
- The file contains custom 'exec' type commands for shell scripts.
- Includes commands for 'sync-external', 'sync-to-external', and 'token-audit'.
- 'token-audit' runs a Python script to analyze per-request token overhead.
- Several 'tq' commands (tq8, tq14, tq27) are defined to switch Ollama models (qwen3 variants).

## Concepts
- shell command automation
- token auditing
- Ollama model switching
- YAML configuration

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
