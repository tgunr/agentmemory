---
type: CommandRun
title: hermes kanban set-model help output
description: Terminal command executed to view CLI usage for model pinning
resource: agentmemory://observation/obs_mxudxtnn_5c4ff08acf49
tags: ["CLI help", "hermes kanban", "model pinning", "worker provider", "commandrun"]
timestamp: 2026-12-19T12:20:25.571017+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 2
confidence: 1
---
# Summary

The user ran the hermes kanban set-model --help command to inspect the CLI usage for pinning a worker to a specific model. The command completed successfully with exit code 0, showing that task_id and model are positional arguments, and --provider specifies the provider name.

## Facts
- Command: export PATH="$HOME/.hermes/bin:$PATH"; hermes kanban set-model --help 2>&1 | head -20
- Exit code: 0, status: ok, duration: 4209 ms
- Positional arguments: task_id, model (or 'none' to clear override)
- Options: -h/--help, --provider PROVIDER
- Provider cleared together with model override

## Concepts
- CLI help
- hermes kanban
- model pinning
- worker provider

_Importance: 2 · Confidence: 1_
