---
type: Error
title: skill_manage write_file failed: parameter name mismatch
description: Attempted to write references/cpu-llama-cpp-linux.md; tool expected file_content, received content
resource: agentmemory://observation/obs_mtkc5mcy_c3184f40b5d6
tags: ["CPU-only LLM inference", "llama.cpp Python server", "GGUF model shards", "Linux headless hosting", "skill_manage parameter mismatch", "error"]
timestamp: 2026-09-02T16:53:59.022849+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 4
confidence: 1
---
# Summary

A post_tool_call observation recorded that skill_manage rejected a write_file action for references/cpu-llama-cpp-linux.md because the input used content instead of the expected file_content parameter. The intended document covered CPU-only llama.cpp deployment, GGUF shard layout, backend stability triage, Hermes title generation config, and a verified llama_cpp.server command shape. Since success is false, no reference file was created or modified.

## Facts
- Tool skill_manage was invoked with action write_file targeting references/cpu-llama-cpp-linux.md
- Tool rejected the call because parameter content was supplied instead of the required file_content
- Output success is false with error: file_content is required for 'write_file'.
- Documentation content covered CPU-only llama.cpp server setup on Linux headless hosts
- Content included verified command: python -m llama_cpp.server --model ... --n_gpu_layers 0 --n_ctx 8192 --n_threads 28 --n_batch 512 --host 127.0.0.1 --port 8080
- No file was written; operation failed before any filesystem change

## Concepts
- CPU-only LLM inference
- llama.cpp Python server
- GGUF model shards
- Linux headless hosting
- skill_manage parameter mismatch

## Files
- `references/cpu-llama-cpp-linux.md`

_Importance: 4 · Confidence: 1_
