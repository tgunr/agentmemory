---
type: CommandRun
title: Check RAM usage and Ollama status via remote SSH
description: Hermes agent SSH to davec@192.168.88.7
resource: agentmemory://observation/obs_mtber09r_8b4e4edb590d
tags: ["process monitoring", "RSS memory usage", "Ollama model server", "SSH remote execution", "Hermes agent", "commandrun"]
timestamp: 2026-08-27T10:56:40.475747+00:00
source: agentmemory
session_id: 20260827_055322_afac71
importance: 3
confidence: 1
---
# Summary

A diagnostic command was run remotely via Hermes agent SSH to check memory pressure and Ollama model residency. The process list shows no significant RAM consumers, and while the word 'ollama' appeared inside the SSH command wrapper itself, ollama ps confirms no models are loaded or running.

## Facts
- Command listed top 12 processes by RSS; all consume approximately 0.1 GB or less
- pgrep matched an SSH command string containing 'ollama' but no actual ollama daemon is running
- ollama ps returned only column headers with no resident models
- Execution occurred over SSH with ControlPersist to 192.168.88.7 as user davec
- Hermes agent session snapshot written to /tmp/hermes-snap-54380765337d.sh

## Concepts
- process monitoring
- RSS memory usage
- Ollama model server
- SSH remote execution
- Hermes agent

## Files
- `/tmp/hermes-snap-54380765337d.sh`

_Importance: 3 · Confidence: 1_
