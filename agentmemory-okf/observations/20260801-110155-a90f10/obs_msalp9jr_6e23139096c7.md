---
type: CommandRun
title: Inspected Hermes Agent configuration via CLI
description: Ran hermes config --help, get model.provider, and get providers
resource: agentmemory://observation/obs_msalp9jr_6e23139096c7
tags: ["Hermes Agent configuration", "LLM provider configuration", "CLI config management", "commandrun"]
timestamp: 2026-08-01T16:43:47.984046+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 3
confidence: 1
---
# Summary

The agent explored the Hermes Agent configuration by checking available config subcommands and querying resolved values. It confirmed the active model provider is "nous" and discovered an apple-fm provider pointing to a local API at localhost:8001/v1, which is relevant for understanding how the agent routes model requests.

## Facts
- hermes config subcommands: show, edit, get, set, unset, path, env-path, check, migrate
- Current model.provider value is "nous"
- apple-fm provider configured at http://localhost:8001/v1 with api_key "not-needed", default_model "system", discover_models true
- Hermes binary located at ~/.local/bin/hermes

## Concepts
- Hermes Agent configuration
- LLM provider configuration
- CLI config management

## Files
- `~/.local/bin/hermes`

_Importance: 3 · Confidence: 1_
