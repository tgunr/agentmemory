---
type: CommandRun
title: Ollama 8B benchmark harness execution failed with exit code 255
description: Ran bench_harness.py against qwen3:latest-128k on localhost:11434
resource: agentmemory://observation/obs_mtblboop_af52a016b676
tags: ["Ollama benchmarking", "llama-server PID tracking", "LLM inference harness", "commandrun"]
timestamp: 2026-08-27T14:00:42.934980+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 5
confidence: 1
---
# Summary

A benchmark harness was launched to test Ollama's qwen3:latest-128k model. The llama-server process was identified as PID 82914, and bench_harness.py was invoked with the model, prompts, output path, server PID, and a 400 token limit. The process exited with code 255 after printing "running code...", indicating the benchmark failed before producing results.

## Facts
- Command loaded Ollama model qwen3:latest-128k and captured llama-server child PID 82914
- Executed /tmp/bench_harness.py with --base-url http://localhost:11434, --model qwen3:latest-128k, --prompts /tmp/prompts.json, --out /tmp/ollama_8b.json, --serve-pid 82914, --max-tokens 400
- Command output was "OLLA_8B_PID=82914\nrunning code..." with exit_code 255
- Benchmark run did not complete successfully; output file /tmp/ollama_8b.json may be incomplete or missing

## Concepts
- Ollama benchmarking
- llama-server PID tracking
- LLM inference harness

## Files
- `/tmp/bench_harness.py`
- `/tmp/prompts.json`
- `/tmp/ollama_8b.json`

_Importance: 5 · Confidence: 1_
