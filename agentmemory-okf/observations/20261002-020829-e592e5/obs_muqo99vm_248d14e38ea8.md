---
type: CommandRun
title: Profile kilocode provider block status check
description: Inspected Hermes agent profiles for kilocode block status and model config
resource: agentmemory://observation/obs_muqo99vm_248d14e38ea8
tags: ["Hermes agent profile configuration", "kilocode provider blocking", "YAML config inspection", "model provider settings", "commandrun"]
timestamp: 2026-10-02T07:59:04.255812+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 5
confidence: 1
---
# Summary

A terminal command iterated over the default, ollama, and worker Hermes profiles to check whether the kilocode provider is blocked in each profiles/config.yaml and to report the configured model provider and default model. All three profiles use kilocode as the provider and kilo-auto/free as the default model, but only the default profile does not block kilocode; ollama and worker both block it.

## Facts
- Command ran in ~/.hermes using hermes-agent/.venv/bin/python3
- default profile: kilocode block = NO, model.provider = kilocode, model.default = kilo-auto/free
- ollama profile: kilocode block = YES, model.provider = kilocode, model.default = kilo-auto/free
- worker profile: kilocode block = YES, model.provider = kilocode, model.default = kilo-auto/free
- Exit code was 0 with no errors

## Concepts
- Hermes agent profile configuration
- kilocode provider blocking
- YAML config inspection
- model provider settings

## Files
- `profiles/default/config.yaml`
- `profiles/ollama/config.yaml`
- `profiles/worker/config.yaml`

_Importance: 5 · Confidence: 1_
