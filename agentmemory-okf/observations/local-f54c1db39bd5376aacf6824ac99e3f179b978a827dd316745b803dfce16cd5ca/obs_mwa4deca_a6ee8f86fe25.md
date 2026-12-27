---
type: CommandRun
title: Ollama and llama-server processes inspected on Mini
description: Local environment diagnostic for Ollama listening on port 11434 and a llama-server model process
resource: agentmemory://observation/obs_mwa4deca_a6ee8f86fe25
tags: ["Ollama server", "llama-server", "local LLM inference", "port 11434", "model blob path", "commandrun"]
timestamp: 2026-11-10T03:17:30.196219+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 3
confidence: 1
---
# Summary

A diagnostic check on the Mini host found the Ollama server running as PID 924 and listening on port 11434, plus a llama-server process serving a local model on 127.0.0.1:58062. The lsof output showed the main listener plus many closed short-lived connections, and the captured output truncated before the brew and launchd checks. This confirms local Ollama inference is active with a large context window and custom llama-server flags.

## Facts
- hostname returned Mini.local and scutil --get LocalHostName returned Mini.
- ollama serve is PID 924 running as user davec and listening on IPv6 TCP *:11434; lsof showed many short-lived IPv6 connections on 11434, mostly CLOSED.
- llama-server PID 56444 runs from /Applications/Ollama.app/Contents/Resources/llama-server with model blob /Volumes/AI/ollama/.ollama/models/blobs/sha256-dde5aa3fc5ffc17176b5e8bdc82f587b24b2678c6c66101bf7da77af9f7ccdff and options --port 58062 --host 127.0.0.1 --no-webui --offline -c 32768 -np 1 --log-verbosity 4 --no-log-prefix --no-log-timestamps --no-jinja --chat-template chatml --flash-attn auto -b 512 -ub 512 --context-shift --keep 4.
- ollama list was running as PID 69014.
- The captured output was truncated during lsof, so the brew services and launchd/LaunchAgent checks did not produce captured results.

## Concepts
- Ollama server
- llama-server
- local LLM inference
- port 11434
- model blob path

## Files
- `/usr/local/bin/ollama`
- `/Applications/Ollama.app/Contents/Resources/llama-server`
- `/Volumes/AI/ollama/.ollama/models/blobs/sha256-dde5aa3fc5ffc17176b5e8bdc82f587b24b2678c6c66101bf7da77af9f7ccdff`

_Importance: 3 · Confidence: 1_
