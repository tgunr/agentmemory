---
type: CommandRun
title: Enumerated Hermes LLM profiles and model configs
description: Scanned /Users/davec/.hermes/profiles/*/config.yaml via piped python3 YAML parser
resource: agentmemory://observation/obs_mtbcku3s_f7bf2673328f
tags: ["Hermes profile configuration", "YAML config parsing", "turboquant MLX models", "pipe to interpreter security risk", "LLM provider configuration", "commandrun"]
timestamp: 2026-08-27T09:55:53.315506+00:00
source: agentmemory
session_id: 20260826_163518_0d6116
importance: 5
confidence: 1
---
# Summary

A shell loop iterated over every Hermes profile directory, parsed each config.yaml with python3, and printed model, turboquant provider default, quick commands, and gateway service name. The output reveals a mix of local turboquant MLX endpoints and remote LLM providers (kilocode, nous), with all profiles sharing the same tq quick-command set. The command was flagged by a security scanner for pipe-to-interpreter execution but was auto-approved.

## Facts
- Nine profiles found: ai, cc, default, develop, ollama, personal, ranch, shop, systems
- All profiles share quick commands: tq08, tq14, tq27, tq-stop
- Local turboquant MLX models configured in default (qwen3-14b-tq4), develop (Qwen3.8-27B-tq4-g64), ollama (qwen3-14b-tq4) profiles
- Remote provider profiles use kilocode (kilo-auto/free, balanced, efficient) and nous (tencent/hy3:free) models
- gateway.service_name is None across all profiles
- Security scan flagged command as HIGH risk for piping cat output directly to python3 interpreter; auto-approved
- API key partially exposed in systems profile output (eyJhbG...4JdE) and should be treated as a secret

## Concepts
- Hermes profile configuration
- YAML config parsing
- turboquant MLX models
- pipe to interpreter security risk
- LLM provider configuration

## Files
- `/Users/davec/.hermes/profiles/*/config.yaml`

_Importance: 5 · Confidence: 1_
