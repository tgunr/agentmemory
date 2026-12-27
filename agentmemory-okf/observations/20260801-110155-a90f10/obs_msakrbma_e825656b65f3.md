---
type: CommandRun
title: Inspect hermes model CLI and provider configuration references
description: Checked interactive model picker help and ollama-launch provider behavior in skills
resource: agentmemory://observation/obs_msakrbma_e825656b65f3
tags: ["hermes model picker", "ollama-launch provider", "provider-agnostic agent", "discover_models", "commandrun"]
timestamp: 2026-08-01T16:17:24.350231+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 4
confidence: 1
---
# Summary

The command inspected the Hermes model picker CLI and searched skills documentation for provider references. It revealed that the interactive `hermes model` command manages provider/model selection, and that the `ollama-launch` provider relies on a static models list rather than live discovery. This matters for understanding why certain Ollama models may not appear in the picker.

## Facts
- `hermes model` interactively selects inference provider and default model; supports --refresh, --portal-url, --inference-url, --client-id, --scope, --no-browser, --timeout, --ca-bundle, --insecure
- Hermes Agent is provider-agnostic, supporting OpenRouter, Anthropic, OpenAI, Google, DeepSeek, xAI, local models, and 20+ others
- `ollama-launch` provider in `~/.hermes/config.yaml` uses `discover_models: false`, so the picker shows only the hard-coded `providers.ollama-launch.models:` list
- Live Ollama probing is disabled because `/v1/models` returns no context metadata
- An `ollama-model-picker-triage` skill exists with a `verify_model_picker_visibility.py` script

## Concepts
- hermes model picker
- ollama-launch provider
- provider-agnostic agent
- discover_models

## Files
- `/Users/davec/.hermes/profiles/ai/skills/autonomous-ai-agents/hermes-agent/SKILL.md`
- `/Users/davec/.hermes/profiles/ai/skills/autonomous-ai-agents/ollama-model-picker-triage/SKILL.md`
- `/Users/davec/.hermes/profiles/ai/skills/autonomous-ai-agents/ollama-model-picker-triage/scripts/verify_model_picker_visibility.py`

_Importance: 4 · Confidence: 1_
