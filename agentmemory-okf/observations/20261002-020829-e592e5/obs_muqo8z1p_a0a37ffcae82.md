---
type: CommandRun
title: Parsed Hermes profile YAML configs for default, ollama, worker
description: Ran from ~/.hermes using hermes-agent/.venv/bin/python3
resource: agentmemory://observation/obs_muqo8z1p_a0a37ffcae82
tags: ["YAML config parsing", "Hermes agent profiles", "kilocode provider block", "commandrun"]
timestamp: 2026-10-02T07:58:50.218595+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 5
confidence: 1
---
# Summary

Verified YAML parsing of three Hermes agent profiles. Each loads successfully and shares identical model settings, but only worker defines an explicit kilocode provider block, indicating a config inconsistency across profiles.

## Facts
- All three profiles (default, ollama, worker) parse OK
- All profiles report model: kilo-auto/free, provider: kilocode, base_url: https://api.kilo.ai/api/gateway
- Only the worker profile has a kilocode provider block; default and ollama do not
- Command exit code was 0 with no error output

## Concepts
- YAML config parsing
- Hermes agent profiles
- kilocode provider block

## Files
- `profiles/default/config.yaml`
- `profiles/ollama/config.yaml`
- `profiles/worker/config.yaml`

_Importance: 5 · Confidence: 1_
