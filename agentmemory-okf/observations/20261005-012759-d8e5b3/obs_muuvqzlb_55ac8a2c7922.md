---
type: CommandRun
title: Check running Ollama/port listeners and Hermes model providers
description: Diagnostic of local LLM service ports and hermes CLI invocation
resource: agentmemory://observation/obs_muuvqzlb_55ac8a2c7922
tags: ["Ollama local server", "port listener diagnostics", "lsof TCP LISTEN", "hermes CLI provider configuration", "local LLM service discovery", "commandrun"]
timestamp: 2026-10-05T06:39:52.749418+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 3
confidence: 1
---
# Summary

Ran a diagnostic checking for running local inference services and Hermes model providers. Ollama is active on port 11434, but no process listens on 8000 (turboquant), 8080, or 8081. The `hermes model list` command is invalid syntax, so registered providers could not be enumerated without finding the correct subcommand.

## Facts
- Ollama server is running: PID 44314, /Applications/Ollama.app/Contents/Resources/ollama serve
- ollama listens on TCP *:11434 (IPv6, PID 44314, user davec)
- No listener on TCP 8000, 8080, or 8081 (no turboquant process detected)
- `hermes model list` failed: "hermes: error: unrecognized arguments: list" (exit code 0 overall)
- hermes accepts global flags like --provider, -m MODEL, --reasoning, and a subcommand; no "model list" subcommand exists

## Concepts
- Ollama local server
- port listener diagnostics
- lsof TCP LISTEN
- hermes CLI provider configuration
- local LLM service discovery

## Files
- `/Applications/Ollama.app/Contents/Resources/ollama`

_Importance: 3 · Confidence: 1_
