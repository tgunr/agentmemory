---
type: CommandRun
title: Ollama benchmark of qwen3 latest-128k and 14b-128k models
description: Local Ollama throughput/memory benchmark using /tmp/bench_harness.py
resource: agentmemory://observation/obs_mtblwpfs_04a894d6a352
tags: ["Ollama benchmark", "llama-server", "token throughput (tok/s)", "time to first token (TTFT)", "peak RSS memory", "qwen3 models", "commandrun"]
timestamp: 2026-08-27T14:17:03.685025+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 4
confidence: 1
---
# Summary

A shell script benchmarked two qwen3 models through a local Ollama server using a Python harness. The latest-128k model completed all phases in roughly 30-32 seconds per 400-token prompt at about 7.9-12.5 tok/s, with the explain phase jumping to 119.8 tok/s and peak RSS around 10.85 GB. The 14b model ran each prompt in about 50 seconds at roughly 7.9 tok/s with about 15.2 GB RSS, but the captured output ended before its explain phase finished.

## Facts
- Script /tmp/run_ollama_bench.sh runs /tmp/bench_harness.py with --base-url http://localhost:11434, --prompts /tmp/prompts.json, --max-tokens 400, and the llama-server PID, writing /tmp/ollama_8b.json and /tmp/ollama_14b.json.
- qwen3:latest-128k: code tps=12.46 total=32.09s, reason tps=12.87 total=31.09s, explain ttft=26.785s tps=119.8 total=30.12s; peak RSS=10852.59 MB.
- qwen3:14b-128k: code tps=7.87 total=50.82s, reason tps=7.96 total=50.22s, with rss about 15183.1 MB; the captured output ended while "explain" was running.
- llama-server PIDs observed: 25788 for the latest-128k model and 56220 for the 14b model.
- TTFT was reported as None for the code and reason phases; only explain reported a TTFT of 26.785s.

## Concepts
- Ollama benchmark
- llama-server
- token throughput (tok/s)
- time to first token (TTFT)
- peak RSS memory
- qwen3 models

## Files
- `/tmp/run_ollama_bench.sh`
- `/tmp/bench_harness.py`
- `/tmp/prompts.json`
- `/tmp/ollama_8b.json`
- `/tmp/ollama_14b.json`

_Importance: 4 · Confidence: 1_
