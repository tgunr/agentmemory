---
type: CommandRun
title: Inspect hermes CLI help and model subcommand
description: Discover available subcommands and model selection flags
resource: agentmemory://observation/obs_mta6mbsc_00fda5d743d4
tags: ["CLI help discovery", "model selection", "commandrun"]
timestamp: 2026-08-26T14:21:19.018036+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 2
confidence: 1
---
# Summary

Ran hermes --help and hermes model --help to discover available CLI commands and options. The CLI exposes a broad set of subcommands; model selection is interactive with optional portal/inference URL and auth flags.

## Facts
- hermes is an AI assistant CLI with tool-calling capabilities supporting many subcommands (chat, model, moa, fallback, gateway, sessions, etc.)
- `hermes model` interactively selects default model and provider
- `hermes model` flags: --refresh, --portal-url, --inference-url, --client-id, --scope, --no-browser, --timeout, --ca-bundle, --insecure
- Global flags include -m MODEL, --provider PROVIDER, --reasoning LEVEL, -t TOOLSETS, --resume SESSION, --worktree, --yolo, --tui, --cli, --dev

## Concepts
- CLI help discovery
- model selection

_Importance: 2 · Confidence: 1_
