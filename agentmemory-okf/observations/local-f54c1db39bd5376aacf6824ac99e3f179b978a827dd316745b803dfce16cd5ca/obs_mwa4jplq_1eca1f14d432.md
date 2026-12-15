---
type: CommandRun
title: Inspect Ollama directory and logs
description: Checking for port conflicts in Ollama server logs
resource: agentmemory://observation/obs_mwa4jplq_1eca1f14d432
tags: ["port conflict", "address already in use", "Ollama", "symlinks", "commandrun"]
timestamp: 2026-11-10T03:22:24.725962+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 5
confidence: 1
---
# Summary

The user inspected the Ollama configuration and log files to diagnose a startup issue. The logs reveal that the Ollama server cannot start because port 11434 is already in use.

## Facts
- Ollama directory ~/.ollama contains symlinks to /Volumes/AI/ollama/ for logs and models
- Server logs show repeated "Error: listen tcp 0.0.0.0:11434: bind: address already in use"
- Port 11434 is currently occupied by another process

## Concepts
- port conflict
- address already in use
- Ollama
- symlinks

## Files
- `~/.ollama/logs/server.log`
- `~/.ollama/config.json`

_Importance: 5 · Confidence: 1_
