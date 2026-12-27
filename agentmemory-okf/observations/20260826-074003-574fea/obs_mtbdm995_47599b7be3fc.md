---
type: discovery
title: turboquant-model-switch skill viewed
description: Skill for switching Hermes between local TurboQuant models on :8000 and cloud model
resource: agentmemory://observation/obs_mtbdm995_47599b7be3fc
tags: ["TurboQuant model switching", "local LLM serving on :8000", "Hermes gateway config", "launchctl kickstart domain", "model_edit.py surgical config edit", "global vs profile config", "discovery"]
timestamp: 2026-08-27T10:24:59.221313+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 7
confidence: 1
---
# Summary

The skill_view tool returned the full turboquant-model-switch skill documentation. It details how to switch Hermes between local TurboQuant models (served on port 8000) and the cloud model, including two critical quirks about global config resolution and launchctl domain usage over SSH, plus workflow, verification, troubleshooting, and side effects.

## Facts
- Skill: turboquant-model-switch, version 1, author davec; tags mlops, local-llm, hermes, turboquant
- Related skills: local-llm-hermes-serving, turboquant-mlx-run, turboquant-mlx-serving
- Prerequisites: tq_switch.sh and model_edit.py under /Users/davec/MCP_Local/turboquant-mlx-work/; live gateway plist ai.hermes.gateway; hermes venv at /Users/davec/.hermes/hermes-agent/.venv/bin/python
- Critical quirk #1: live gateway resolves model/provider from global ~/.hermes/config.yaml model: block, NOT profiles/<name>/config.yaml; both scripts target global config
- Critical quirk #2: over SSH use launchctl kickstart -k with domain user/<uid>/ai.hermes.gateway; gui/<uid>/ form silently fails
- Switch to local model: bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh 14 (or 27, 8) — tears down existing serve, writes marker file, calls model_edit.py, bounces gateway (~2s outage)
- model_edit.py rewrites global model: block: default→local path, provider→turboquant, base_url→http://127.0.0.1:8000/v1, context_length→native; preserves other sub-keys; idempotent
- Expected local state: Model = /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4, Provider = turboquant; verify via hermes status | grep -iE "Model:|Provider:"
- Restore cloud: bash .../tq_switch.sh stop — sets model: to kilocode/tencent/hy3:free (provider kilocode, empty base_url) and bounces gateway; leaves Ollama on :11434 running
- Switch commands (/tq14, /tq8, /tq27) call tear_down_ollama() to free RAM; stop does not; missing Ollama teardown after switch is the switch path's bug
- Known side effect: cron jobs created on cloud model show config drift and skip until re-pinned via hermes cron edit <job-id> --provider turboquant --model <model-id>
- model_edit.py contract: model_edit.py <config_path> <default> <provider> <base_url> <context_length>; surgical line-based edit; appends model: block at EOF if missing; only touches four managed sub-keys

## Concepts
- TurboQuant model switching
- local LLM serving on :8000
- Hermes gateway config
- launchctl kickstart domain
- model_edit.py surgical config edit
- global vs profile config

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `/Users/davec/MCP_Local/turboquant-mlx-work/model_edit.py`
- `/Users/davec/.hermes/config.yaml`

_Importance: 7 · Confidence: 1_
