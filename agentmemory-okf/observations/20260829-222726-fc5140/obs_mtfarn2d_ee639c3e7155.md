---
type: CommandRun
title: Investigate cold-start fm_router load behind first /optimize slowness
description: Timed cold-cache optimize.py run after stopping all ollama models
resource: agentmemory://observation/obs_mtfarn2d_ee639c3e7155
tags: ["fm_router", "cold start", "LLM classifier", "ollama", "optimize.py", "commandrun"]
timestamp: 2026-08-30T04:16:16.254450+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 4
confidence: 1
---
# Summary

The command investigated why the first /optimize of a session is slow by grepping classify.py/router.py for fm_router usage and timing a cold-cache optimize.py invocation. It confirmed fm_router is the external classifier binary resolved from ~/.kilo/bin, that router.py is absent, and that a fully cold run completes in roughly 1.4 seconds.

## Facts
- classify.py defines DEFAULT_FM_ROUTER = os.path.expanduser("~/.kilo/bin/fm_router")
- classify.py falls back to ~/.config/kilo/bin/fm_router and ~/.startup/.kilo/bin/fm_router
- classify.py run_classifier passes the prompt verbatim to fm_router with no shell interpolation
- router.py does not exist in the scripts directory (grep error)
- All loaded ollama models were stopped before timing
- Cold-cache optimize.py run completed in 1.439s real time, exit code 0

## Concepts
- fm_router
- cold start
- LLM classifier
- ollama
- optimize.py

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`

_Importance: 4 · Confidence: 1_
