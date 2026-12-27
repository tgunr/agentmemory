---
type: CommandRun
title: Verified kilocode provider config across hermes profiles
description: Ran python yaml parser against default/ollama/worker profiles and root config
resource: agentmemory://observation/obs_muqo9s05_fd3b6eaf6773
tags: ["YAML configuration parsing", "provider configuration", "model provider selection", "hermes agent profiles", "commandrun"]
timestamp: 2026-10-02T07:59:27.747028+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 5
confidence: 1
---
# Summary

Executed a loop that parsed config.yaml for each hermes profile using the project venv, confirming every profile contains a kilocode provider block and is pointed at kilocode/kilo-auto/free. The root hermes config remains kilocode but uses kilo-auto/efficient instead, indicating profile-level overrides differ from the root default.

## Facts
- Command ran in ~/.hermes using venv python at hermes-agent/.venv/bin/python3
- Profiles default, ollama, and worker all parsed OK with kilocode block present
- All three profiles report model provider: kilocode, model default: kilo-auto/free
- Root model config shows provider kilocode, default kilo-auto/efficient (differs from profiles)
- Exit code 0, no errors

## Concepts
- YAML configuration parsing
- provider configuration
- model provider selection
- hermes agent profiles

## Files
- `~/.hermes/hermes-agent/.venv/bin/python3`
- `~/.hermes/profiles/default/config.yaml`
- `~/.hermes/profiles/ollama/config.yaml`
- `~/.hermes/profiles/worker/config.yaml`

_Importance: 5 · Confidence: 1_
