---
type: CommandRun
title: Filesystem lstat/listdir benchmark on AI volumes
description: Python benchmark comparing nested vs flat share performance
resource: agentmemory://observation/obs_mwa5ta1n_7457148dbfd0
tags: ["file system benchmarking", "lstat performance", "ollama model blob storage", "volume performance comparison", "commandrun"]
timestamp: 2026-11-10T03:57:50.744989+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 5
confidence: 1
---
# Summary

Ran a Python benchmark via terminal to measure lstat and listdir latency on different volume layouts used for Ollama model storage. Results show sub-millisecond lstat latency across nested and flat shares, with directory listing of 422 blob entries taking 180ms and 100 individual lstats taking 228ms, indicating acceptable filesystem performance for the model blob store.

## Facts
- Tested three paths: /Volumes/ai/ollama/.ollama/models/blobs (nested ds), /Volumes/ai (root), /Volumes/beta/3cl (flat share)
- 30 lstat iterations per path showed 0.0ms median on all volumes
- /Volumes/beta/3cl max lstat was 0.8ms; others 0.0ms max
- listdir of /Volumes/ai/ollama/.ollama/models/blobs returned 422 entries in 180ms
- 100 distinct lstats on blob entries took 228ms
- Command completed with exit code 0, no errors

## Concepts
- file system benchmarking
- lstat performance
- ollama model blob storage
- volume performance comparison

## Files
- `/Volumes/ai/ollama/.ollama/models/blobs`
- `/Volumes/ai`
- `/Volumes/beta/3cl`

_Importance: 5 · Confidence: 1_
