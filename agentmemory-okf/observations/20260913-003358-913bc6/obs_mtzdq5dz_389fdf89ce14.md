---
type: CommandRun
title: Process listing reveals Hermes, Kilo, and Ollama services running locally
description: ps aux grep for kilo/hermes/ollama processes
resource: agentmemory://observation/obs_mtzdq5dz_389fdf89ce14
tags: ["process monitoring", "local LLM inference", "Hermes agent framework", "Ollama", "Kilo Code", "llama-server", "commandrun"]
timestamp: 2026-09-13T05:34:29.056015+00:00
source: agentmemory
session_id: 20260913_003358_913bc6
importance: 5
confidence: 1
---
# Summary

A process inspection command listed running processes matching kilo, hermes, and ollama, revealing an active local AI development stack with the Hermes agent framework, Kilo Code extension, Ollama model server, and multiple llama.cpp inference backends operating on localhost ports.

## Facts
- Hermes CLI agent (PID 76312) running hermes_cli.main serve on 127.0.0.1:0 via venv python
- Kilo Code extension v7.6.0 (PID 68326) running kilo serve on port 0 from VS Code extensions directory
- Ollama server (PID 20501) running /usr/local/bin/ollama serve
- Hermes isolated serve instances on PIDs 70074 and 61523 using pyenv Python 3.13.2 with SSH session tokens
- Llama.cpp server (PID 57694) on port 18434 via Hermes runtime b10679 metal with models-dir configured
- Ollama.app model server (PID 38139) on port 51621 loading a specific model blob with 32768 context
- KiloUsageBar script (PID 56968) and basic-memory watch_and_clean.sh scripts (PIDs 85758, 85753) running

## Concepts
- process monitoring
- local LLM inference
- Hermes agent framework
- Ollama
- Kilo Code
- llama-server

## Files
- `/usr/local/bin/ollama`
- `/Users/davec/.hermes/hermes-agent/venv/bin/python`
- `/Users/davec/.vscode/extensions/kilocode.kilo-code-7.6.0-darwin-arm64/bin/kilo`
- `/Users/davec/.hermes/runtimes/llamacpp/b10679/metal/llama-b10679/llama-server`
- `/Applications/Ollama.app/Contents/Resources/llama-server`

_Importance: 5 · Confidence: 1_
