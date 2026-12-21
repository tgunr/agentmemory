---
type: CommandRun
title: Model router routes two simple tasks to local Ollama model
description: Router test via execute_code/terminal for workspace listing and summarization
resource: agentmemory://observation/obs_muuvt0ms_0faf379ce7eb
tags: ["model selection routing", "Ollama", "local LLM routing", "cheap task tier", "free cost signal", "commandrun"]
timestamp: 2026-10-05T06:41:27.407801+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 2
confidence: 1
---
# Summary

The model-selection router was tested against two simple tasks and consistently chose the free local Ollama model qwen2.5-coder:1.5b at tier 1. This confirms the routing behavior and available local model for cheap tasks in this environment.

## Facts
- Ran /Users/davec/.hermes/hermes-agent/.venv/bin/python3 against /Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py with queries 'list folders in the workspace' and 'summarize this text'.
- Both queries returned TASK_TYPE cheap, TARGET_TIER 1, PROVIDER ollama-launch, MODEL qwen2.5-coder:1.5b, COST_SIGNAL free, and OLLAMA_AVAILABLE 100.
- Selection reason for both: Picked by score (lower=better): tier=1, vram=1.0GB, task=cheap, target_tier=1.
- Both outputs included REPROMPT equal to the original request and a note to apply manually with /model before answering for a different path; command exited 0 after 3.64 seconds with 640 bytes of stdout, not truncated.

## Concepts
- model selection routing
- Ollama
- local LLM routing
- cheap task tier
- free cost signal

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py`
- `/Users/davec/.hermes/hermes-agent/.venv/bin/python3`

_Importance: 2 · Confidence: 1_
