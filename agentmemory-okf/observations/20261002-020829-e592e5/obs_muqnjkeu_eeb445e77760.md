---
type: discovery
title: Scan turboquant references in Hermes configs
description: Searching for turboquant, qwen3, and local API endpoints in config files
resource: agentmemory://observation/obs_muqnjkeu_eeb445e77760
tags: ["local api endpoint", "model switching script", "configuration profiles", "turboquant", "qwen3", "discovery"]
timestamp: 2026-10-02T07:39:04.852206+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 5
confidence: 1
---
# Summary

Performed a global grep across Hermes configuration files and environment files to map out all dependencies on the turboquant service. Discovered that several profiles use a specific shell script for model switching and point to a local API endpoint on port 8000.

## Facts
- Turboquant is used across multiple profiles: ai, cc, default, ollama, and personal.
- The turboquant API is hosted at http://127.0.0.1:8000/v1 or http://localhost:8000/v1.
- Models referenced include qwen3-14b-tq4, Qwen3.8-27B-tq4-g64, and qwen3-8b-tq4.
- A shell script `tq_switch.sh` is used to manage turboquant (commands: 8, 14, 27, stop).
- Turboquant configuration is heavily integrated into `profiles/*/config.yaml`.

## Concepts
- local api endpoint
- model switching script
- configuration profiles
- turboquant
- qwen3

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/ai/config.yaml`
- `~/.hermes/profiles/cc/config.yaml`
- `~/.hermes/profiles/default/config.yaml`
- `~/.hermes/profiles/ollama/config.yaml`
- `~/.hermes/profiles/personal/config.yaml`

_Importance: 5 · Confidence: 1_
