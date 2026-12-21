---
type: CommandRun
title: Ollama processes and app location inspected
description: Terminal command checked running ollama processes and app bundle presence
resource: agentmemory://observation/obs_mxvzsn2z_3187c210d6d9
tags: ["ollama", "llama-server", "process inspection", "pgrep", "mdfind", "commandrun"]
timestamp: 2026-12-20T15:20:01.499066+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 3
confidence: 1
---
# Summary

A terminal inspection confirmed three ollama-related processes are active: the ollama serve binary, a freefall CLI server using the ollama:qwen3-vl:4b-instruct provider on port 8765, and a llama-server instance on port 55573 loading a model from /Volumes/AI/ollama/.ollama/models. Ollama.app is installed at /Applications/Ollama.app. This verifies the local LLM serving stack is operational.

## Facts
- Command: pgrep -lf ollama | head; echo "---"; ls /Applications/Ollama.app 2>/dev/null; mdfind -name "Ollama.app" 2>/dev/null | head -3
- PID 21431: /usr/local/bin/ollama serve is running
- PID 41256: python -m freefall.cli serve --host 127.0.0.1 --port 8765 --app-provider ollama:qwen3-vl:4b-instruct is running
- PID 59750: llama-server running model blob sha256-7f403014... on port 55573, host 127.0.0.1, offline mode, context 32768
- /Applications/Ollama.app exists and contains Contents directory
- Command completed successfully with exit_code 0

## Concepts
- ollama
- llama-server
- process inspection
- pgrep
- mdfind

## Files
- `/Applications/Ollama.app`
- `/usr/local/bin/ollama`
- `/Volumes/AI/ollama/.ollama/models/blobs/sha256-7f4030143c1c477224c5434f8272c662a8b042079a0a584f0a27a1684fe2e1fa`

_Importance: 3 · Confidence: 1_
