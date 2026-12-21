---
type: CommandRun
title: List ~/.ollama directory contents and symlink targets
description: Inspecting Ollama local config, models and logs layout
resource: agentmemory://observation/obs_mrwq3t96_72791acfbb20
tags: ["Ollama", "symlink", "model storage", "external volume", "local LLM server configuration", "start-ollama.sh", "commandrun"]
timestamp: 2026-07-22T23:38:18.711852+00:00
source: agentmemory
session_id: 20260717_072856_eb99fe
importance: 2
confidence: 1
---
# Summary

Listing of the Ollama home directory shows that both the models and logs directories are symlinked to an external volume at /Volumes/AI/ollama/.ollama/, indicating model storage is offloaded off the boot drive. Config files (config.json, config.yaml, server.json) and an SSH keypair coexist with an executable start-ollama.sh launcher script.

## Facts
- Command: ls -la /Users/davec/.ollama (exit code 0)
- Directory contains 14 entries including .DS_Store, backup/, cache/, config.json (480 B, mode 600), config.yaml (72 B), history (10762 B, mode 600), server.json (68 B)
- SSH keypair present: id_ed25519 (387 B, mode 600) and id_ed25519.pub (81 B), dated Nov 11 2024
- Symlinks: logs -> /Volumes/AI/ollama/.ollama/logs/ and models -> /Volumes/AI/ollama/.ollama/models
- start-ollama.sh is executable (mode 755, 1491 B)
- models symlink dated Jul 30 2025; logs symlink dated Apr 13 2025
- config.json and history last modified Jul 22 16:53; server.json modified Jul 1 13:12

## Concepts
- Ollama
- symlink
- model storage
- external volume
- local LLM server configuration
- start-ollama.sh

## Files
- `/Users/davec/.ollama`
- `/Users/davec/.ollama/config.json`
- `/Users/davec/.ollama/config.yaml`
- `/Users/davec/.ollama/server.json`
- `/Users/davec/.ollama/start-ollama.sh`
- `/Users/davec/.ollama/models`
- `/Users/davec/.ollama/logs`
- `/Users/davec/.ollama/history`
- `/Volumes/AI/ollama/.ollama/models`
- `/Volumes/AI/ollama/.ollama/logs/`

_Importance: 2 · Confidence: 1_
