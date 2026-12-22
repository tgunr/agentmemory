---
type: CommandRun
title: Benchmark file read latency across mounted shares
description: Python script timed read(4096) on up to 40 files per directory
resource: agentmemory://observation/obs_mwa63ekq_e5958d8e8056
tags: ["file I/O benchmarking", "read latency profiling", "mounted share performance", "commandrun"]
timestamp: 2026-11-10T04:05:43.171957+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 4
confidence: 1
---
# Summary

A Python benchmark script measured sequential file read latency across five mounted share directories by reading the first 4096 bytes of up to 40 files per path. The ollama metadata directory showed the slowest reads (42.3ms median, 131.6ms max), while the beta share was fastest (1.7ms). The results characterize storage performance differences across volumes for model file access patterns.

## Facts
- /Volumes/ai/ollama/.ollama/models/metadata: n=40 median=42.3ms max=131.6ms
- /Volumes/ai/ollama/.ollama/models/manifests/registry.ollama.ai/library: no files
- /Volumes/beta/3cl: n=2 median=1.7ms max=1.7ms
- /Volumes/alpha: n=4 median=16.1ms max=22.8ms
- /Volumes/davec: n=13 median=19.6ms max=65.6ms
- Exit code 0, completed within 200s timeout

## Concepts
- file I/O benchmarking
- read latency profiling
- mounted share performance

## Files
- `/Volumes/ai/ollama/.ollama/models/metadata`
- `/Volumes/ai/ollama/.ollama/models/manifests/registry.ollama.ai/library`
- `/Volumes/beta/3cl`
- `/Volumes/alpha`
- `/Volumes/davec`

_Importance: 4 · Confidence: 1_
