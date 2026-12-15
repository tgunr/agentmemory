---
type: CommandRun
title: Inspect Ollama Process and Thread State
description: Querying Ollama API and sampling thread syscalls
resource: agentmemory://observation/obs_mwa4jyet_c54f64350c14
tags: ["Ollama API", "thread debugging", "syscall monitoring", "pthread_cond_wait", "Llama 3.2", "commandrun"]
timestamp: 2026-11-10T03:22:36.144689+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 5
confidence: 1
---
# Summary

The command investigates the current state of the Ollama service by querying its internal process list and sampling thread stack traces. This is used to diagnose potential hangs or performance issues by checking for blocked syscalls like read and directory operations.

## Facts
- Ollama API /api/ps returns 200 OK
- Loaded model: llama3.2:3b (Q4_K_M quantization)
- Multiple threads are in _pthread_cond_wait state
- One thread is blocked on __getdirentries64 via fdopendir
- One thread is blocked on a read syscall

## Concepts
- Ollama API
- thread debugging
- syscall monitoring
- pthread_cond_wait
- Llama 3.2

## Files
- `/tmp/ollama_sample.txt`

_Importance: 5 · Confidence: 1_
