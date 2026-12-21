---
type: CommandRun
title: RAM usage check: top consumer 8.68 GB Python, Ollama serving active
description: Diagnostic ps/pgrep check on macOS to profile memory and confirm local LLM server status
resource: agentmemory://observation/obs_mtbeu6ao_16b30dfe4eb2
tags: ["memory usage profiling", "Ollama local inference server", "process inspection with ps and pgrep", "macOS arm64", "Python virtualenv (venv)", "commandrun"]
timestamp: 2026-08-27T10:59:08.253954+00:00
source: agentmemory
session_id: 20260827_055322_afac71
importance: 3
confidence: 1
---
# Summary

Ran a read-only diagnostic to profile top RAM consumers and verify whether a local Ollama server was alive. The turboquant-mlx virtualenv Python process dominates memory at 8.68 GB, and Ollama serve is confirmed running under the bundled Ollama app (PIDs 86858/86862). Useful for inferring inference capacity and deciding whether a model load is plausible or the memory-heavy Python process is a concern.

## Facts
- Top RAM consumer is PID 98051 at 8.68 GB, running /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python
- Next largest: Hermes.app framework PID 80586 at 0.30 GB, pyenv python3.13 PID 50694 at 0.29 GB, corespotlightd PID 660 at 0.22 GB, Neo.app PID 82687 at 0.11 GB
- Ollama is actually running: PID 86858 /Applications/Ollama.app/Contents/MacOS/Ollama --fast-startup and PID 86862 /Applications/Ollama.app/Contents/Resources/ollama serve
- pgrep also matched Hermes hook export lines (AI_AGENT/HERMES_AGENT exports and a /tmp/hermes-snap-*.sh temp file), i.e. harness noise rather than an Ollama process, but the real Ollama PIDs are present
- Command exited with code 0

## Concepts
- memory usage profiling
- Ollama local inference server
- process inspection with ps and pgrep
- macOS arm64
- Python virtualenv (venv)

## Files
- `/Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python`
- `/Applications/Ollama.app/Contents/Resources/ollama serve`

_Importance: 3 · Confidence: 1_
