---
type: file_edit
title: Update LLM benchmarking critical rules
description: Enhancing documentation for local inference benchmarking accuracy
resource: agentmemory://observation/obs_mtbm7xcv_8b0d00170c9b
tags: ["LLM benchmarking", "wedged-but-alive", "RAM contention", "RSS (Resident Set Size)", "local inference", "file_edit"]
timestamp: 2026-08-27T14:25:47.164548+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 6
confidence: 1
---
# Summary

The skill documentation was updated to include critical safeguards against misleading benchmark results. These updates address "wedged-but-alive" servers and RAM interference from resident background processes like Ollama's llama-server.

## Facts
- Added rule 0: Verify server generation capability to avoid "wedged-but-alive" states (e.g., TurboQuant on :8000).
- Added rule 1b: Explicitly mandate unloading competing engines (Ollama or TurboQuant) to prevent RAM contention on ≤32 GB systems.
- Provided specific command for Ollama unload: `curl -X POST http://localhost:11434/api/generate -d '{"model":"<m>","keep_alive":0}'`.

## Concepts
- LLM benchmarking
- wedged-but-alive
- RAM contention
- RSS (Resident Set Size)
- local inference

## Files
- `/Users/davec/.hermes/skills/mlops/local-llm-inference-benchmark/SKILL.md`

_Importance: 6 · Confidence: 1_
