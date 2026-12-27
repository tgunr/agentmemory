---
type: CommandRun
title: Ollama benchmark script launched in background
description: Terminal tool executed a heredoc-created bash script to benchmark two Qwen3 models via Ollama
resource: agentmemory://observation/obs_mtblo6s8_021f59babdfc
tags: ["Ollama benchmarking", "llama-server process monitoring", "Python benchmark harness", "shell heredoc script creation", "commandrun"]
timestamp: 2026-08-27T14:10:26.255911+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 5
confidence: 1
---
# Summary

A background terminal command created and ran an Ollama benchmarking shell script. The script warms up each model, identifies the llama-server PID, then invokes a Python benchmark harness to run prompts against qwen3:latest-128k and qwen3:14b-128k, saving JSON results. The process launched successfully as PID 17806 and will notify on completion.

## Facts
- Command ran in background mode with timeout 900s
- Created /tmp/run_ollama_bench.sh via heredoc then executed it
- Uses Python harness /tmp/bench_harness.py with prompts from /tmp/prompts.json
- Benchmarks models qwen3:latest-128k and qwen3:14b-128k against localhost:11434
- Outputs written to /tmp/ollama_8b.json and /tmp/ollama_14b.json
- Detects llama-server process via ps/awk for serve-pid tracking
- Max tokens set to 400 per benchmark run
- Background process started: pid 17806, session_id proc_d2cf18db9289, exit_code 0
- Command was flagged for shell execution via heredoc and auto-approved by smart approval
- Watch pattern: "ALL OLLAMA BENCH DONE"

## Concepts
- Ollama benchmarking
- llama-server process monitoring
- Python benchmark harness
- shell heredoc script creation

## Files
- `/tmp/run_ollama_bench.sh`
- `/tmp/bench_harness.py`
- `/tmp/prompts.json`
- `/tmp/ollama_8b.json`
- `/tmp/ollama_14b.json`

_Importance: 5 · Confidence: 1_
