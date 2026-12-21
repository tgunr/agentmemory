---
type: CommandRun
title: Inspect top-level YAML config keys per hermes profile
description: Ran in ~/.hermes using hermes-agent/.venv/bin/python3
resource: agentmemory://observation/obs_muqo02xl_08f4084b35c6
tags: ["YAML configuration", "hermes profiles", "config schema", "commandrun"]
timestamp: 2026-10-02T07:51:55.350226+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 5
confidence: 1
---
# Summary

A shell loop dumped sorted top-level YAML keys for each hermes config profile to compare schema coverage. The ai and default profiles are minimal, while cc, designer, ollama, and systems share a large common key set; designer adds desktop/image_gen/moa keys. Output was truncated before systems finished and before worker and root config keys were printed, so those remain unknown.

## Facts
- Command iterated profiles ai, cc, default, designer, ollama, systems, worker and printed sorted top-level keys from profiles/$p/config.yaml, then root config.yaml
- ai keys: _config_version, agent, auxiliary, command_allowlist, compression, display, known_plugin_toolsets, mcp_servers, memory, model, onboarding, platform_toolsets, plugins, providers, quick_commands, skills, terminal, tts
- default keys: _config_version, agent, command_allowlist, mcp_servers, memory, model, plugins, providers, quick_commands, skills
- cc, designer, ollama, systems share a large common key set including approvals, bedrock, browser, checkpoints, code_execution, context, cron, curator, dashboard, delegation, gateway, goals, kanban, logging, lsp, mcp_servers, memory, model, model_catalog, network, plugins, providers, skills, terminal, tools, toolsets, tts, web, x_search and more
- designer additionally has desktop, foo, image_gen, known_builtin_toolsets, local_runtime, mcp_discovery_timeout, moa
- ollama additionally has discord, matrix, mattermost, slack, telegram; cc also has these plus fallbacks
- Output truncated during systems profile; worker profile keys and root config.yaml keys were not captured
- Config files inspected: ~/.hermes/profiles/*/config.yaml and ~/.hermes/config.yaml

## Concepts
- YAML configuration
- hermes profiles
- config schema

## Files
- `~/.hermes/profiles/ai/config.yaml`
- `~/.hermes/profiles/cc/config.yaml`
- `~/.hermes/profiles/default/config.yaml`
- `~/.hermes/profiles/designer/config.yaml`
- `~/.hermes/profiles/ollama/config.yaml`
- `~/.hermes/profiles/systems/config.yaml`
- `~/.hermes/profiles/worker/config.yaml`
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
