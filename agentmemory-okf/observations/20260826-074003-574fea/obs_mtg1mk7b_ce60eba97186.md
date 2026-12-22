---
type: file_write
title: Wrote TurboQuant-MLX macOS operations guide
description: Local OpenAI-compatible server documentation for unified-memory single-model switching
resource: agentmemory://observation/obs_mtg1mk7b_ce60eba97186
tags: ["local LLM server", "macOS unified memory", "MLX", "TurboQuant", "launchd KeepAlive", "wedged worker diagnosis", "port 8000", "file_write"]
timestamp: 2026-08-30T16:48:08.897600+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 5
confidence: 1
---
# Summary

A markdown reference file was written documenting how to operate TurboQuant-MLX on macOS, including the single-model switch script, the wedged-worker failure mode, memory-pressure root cause, remediation steps, and the port-8000 requirement. This matters because it captures operational knowledge for debugging a local LLM server where naive health checks pass but generation fails.

## Facts
- Wrote 4004 bytes to /Users/davec/.hermes/profiles/ai/skills/autonomous-ai-agents/local-model-providers/references/turboquant-mlx.md
- Directory structure was created during write; file verified; lint skipped for .md
- Switch script loads exactly one model at a time on port 8000: 8→qwen3-8b-tq4, 14→qwen3-14b-tq4, 27→Qwen3.8-27B-tq4-g64, stop→unload+pkill
- Documents silent-hang signature: /health and /v1/models pass but generations hang or 500 due to wedged worker with low RSS zombie listener
- Root cause is memory pressure; 14B needs ~8 GB resident, worker crash-loops under high load avg while launchd KeepAlive holds dead listener
- Fix order: tq_switch.sh stop, free headroom via suspend-mini.sh (GUI apps + optionally Ollama), confirm free RAM via vm_stat, reload model, verify generation not just health
- Port-mismatch gotcha: server always :8000; stale provider api: pointing at :8080 causes silent hangs with no error

## Concepts
- local LLM server
- macOS unified memory
- MLX
- TurboQuant
- launchd KeepAlive
- wedged worker diagnosis
- port 8000

## Files
- `/Users/davec/.hermes/profiles/ai/skills/autonomous-ai-agents/local-model-providers/references/turboquant-mlx.md`

_Importance: 5 · Confidence: 1_
