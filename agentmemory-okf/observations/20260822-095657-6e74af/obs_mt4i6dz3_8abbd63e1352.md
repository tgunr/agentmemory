---
type: CommandRun
title: Inspected model-selection-routing skill and ran router.py
description: Terminal command listing references/scripts/state and executing the router with a test task
resource: agentmemory://observation/obs_mt4i6dz3_8abbd63e1352
tags: ["model selection routing", "LLM router", "cost-based model selection", "ollama integration", "commandrun"]
timestamp: 2026-08-22T14:58:13.691843+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 5
confidence: 1
---
# Summary

The agent ran a terminal command to inspect the model-selection-routing skill layout and execute router.py directly. The router successfully selected a low-cost local model (qwen2.5-coder:1.5b via ollama-launch) for a cheap summarization task, confirming the cost-based routing path works. The absence of a state directory suggests runtime state is either not yet initialized or stored elsewhere.

## Facts
- References directory contains 5 files: capability-scoring.md, cli-dispatch.md, models.yaml, router-template.md, slash-command-surfacing.md
- Scripts directory contains router.py (16,668 bytes) plus __pycache__
- State directory does not exist at /Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/state/
- Router classified task "summarize this text" as task_type=cheap, target_tier=1
- Selected provider ollama-launch, model qwen2.5-coder:1.5b, VRAM 1.0GB, cost signal free
- OLLAMA_AVAILABLE reported as 98; exit code 0

## Concepts
- model selection routing
- LLM router
- cost-based model selection
- ollama integration

## Files
- `~/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py`
- `~/.hermes/skills/autonomous-ai-agents/model-selection-routing/references/models.yaml`
- `~/.hermes/skills/autonomous-ai-agents/model-selection-routing/state/`

_Importance: 5 · Confidence: 1_
