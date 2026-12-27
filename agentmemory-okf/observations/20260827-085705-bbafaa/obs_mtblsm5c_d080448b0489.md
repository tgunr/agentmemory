---
type: CommandRun
title: Ollama benchmark process timed out after 180s
description: Session proc_d2cf18db9289 running /tmp/run_ollama_bench.sh
resource: agentmemory://observation/obs_mtblsm5c_d080448b0489
tags: ["LLM benchmarking", "Ollama", "llama-server", "process timeout", "性能基准测试", "commandrun"]
timestamp: 2026-08-27T14:13:52.796138+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 5
confidence: 1
---
# Summary

A background process was started to run Ollama benchmarks for two Qwen3 models using /tmp/run_ollama_bench.sh. The wait call timed out at the configured 180s limit while the qwen3:latest-128k model was still mid-benchmark (on the explain task); the qwen3:14b-128k model never began. The process remains running and should be polled again or monitored with terminal(background=true, notify_on_complete=true).

## Facts
- Process session ID: proc_d2cf18db9289
- Command: bash /tmp/run_ollama_bench.sh benchmarking qwen3:latest-128k and qwen3:14b-128k via Ollama
- Status: timeout; requested 240s wait clamped to 180s limit; process still running at 218s uptime
- llama-server PID: 25788 (Ollama.app/Contents/Resources/llama-server)
- qwen3:latest-128k partial results: code ttft=None toks=400 tps=12.46 total=32.09s rss=10797.8MB; reason ttft=None toks=400 tps=12.87 total=31.09s rss=10797.8MB; explain in progress when timeout hit
- qwen3:14b-128k benchmark had not started before timeout
- Output files targeted: /tmp/ollama_8b.json and /tmp/ollama_14b.json

## Concepts
- LLM benchmarking
- Ollama
- llama-server
- process timeout
- 性能基准测试

## Files
- `/tmp/run_ollama_bench.sh`
- `/tmp/bench_harness.py`
- `/tmp/prompts.json`
- `/tmp/ollama_8b.json`
- `/tmp/ollama_14b.json`

_Importance: 5 · Confidence: 1_
