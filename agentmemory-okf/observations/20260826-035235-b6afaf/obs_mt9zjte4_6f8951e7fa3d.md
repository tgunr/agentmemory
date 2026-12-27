---
type: CommandRun
title: Checked Hermes config mtimes and backend process start times
description: Terminal inspection of Ollama and develop profile configs plus live backend PIDs
resource: agentmemory://observation/obs_mt9zjte4_6f8951e7fa3d
tags: ["process start time inspection", "config file modification timestamp", "Hermes backend lifecycle", "commandrun"]
timestamp: 2026-08-26T11:03:24.553799+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 2
confidence: 1
---
# Summary

A terminal command compared modification timestamps of two Hermes profile config YAML files and queried start times for two running backend processes (desktop SSH backend and gateway). Both config files share the same mtime, and both backend processes were started on Aug 25, 2026. This is routine state verification with no errors.

## Facts
- Config files /Users/davec/.hermes/profiles/ollama/config.yaml and /Users/davec/.hermes/profiles/develop/config.yaml both modified Aug 26 05:51:04
- Desktop SSH backend PID 27156 started Tue Aug 25 11:16:52 2026
- Gateway PID 99069 started Tue Aug 25 12:22:24 2026
- Command exit code 0, no error

## Concepts
- process start time inspection
- config file modification timestamp
- Hermes backend lifecycle

## Files
- `/Users/davec/.hermes/profiles/ollama/config.yaml`
- `/Users/davec/.hermes/profiles/develop/config.yaml`

_Importance: 2 · Confidence: 1_
