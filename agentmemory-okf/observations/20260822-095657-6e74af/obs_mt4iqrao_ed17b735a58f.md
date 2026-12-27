---
type: CommandRun
title: Tested /route dispatch on default Hermes profile
description: Verified router output for a "cheap" task using split-line command via venv python
resource: agentmemory://observation/obs_mt4iqrao_ed17b735a58f
tags: ["model routing", "tier selection / scoring", "Ollama local models", "CLI /route command", "Hermes agent bootstrap and import path hardening", "commandrun"]
timestamp: 2026-08-22T15:14:04.077394+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 4
confidence: 1
---
# Summary

A diagnostic check confirmed that the /route command dispatches a cheap summarization request on the default Hermes profile to the local Ollama model qwen2.5-coder:1.5b at tier 1 with free cost. This validates that model routing and tier selection work as expected when invoked from the CLI with a manually loaded profile environment.

## Facts
- Command ran from ~/.hermes/hermes-agent using venv/bin/python with HERMES_HOME=~/.hermes/profiles/default, HERMES_SESSION_KEY=test, HERMES_INTERACTIVE=1
- Initialized hermes_bootstrap.harden_import_path() then cli.HermesCLI(model=None, compact=True, verbose=False) and invoked cli.process_command('/route summarize this text') with stdout/stderr captured
- Default profile routing for task "summarize this text" produced TASK_TYPE: cheap, TARGET_TIER: 1, PROVIDER: ollama-launch, MODEL: qwen2.5-coder:1.5b
- Router reason was score-based (lower=better): tier=1, vram=1.0GB, task=cheap, target_tier=1; COST_SIGNAL: free; OLLAMA_AVAILABLE: 98
- Output included instruction: "Apply manually with /model before answering if you want a different path."; exit code 0, no error

## Concepts
- model routing
- tier selection / scoring
- Ollama local models
- CLI /route command
- Hermes agent bootstrap and import path hardening

## Files
- `~/.hermes/hermes-agent/cli.py`
- `~/.hermes/profiles/default`

_Importance: 4 · Confidence: 1_
