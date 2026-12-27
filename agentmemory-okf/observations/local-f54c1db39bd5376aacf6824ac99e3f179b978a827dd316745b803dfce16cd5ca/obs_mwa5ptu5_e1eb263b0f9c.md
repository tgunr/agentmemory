---
type: CommandRun
title: Stat latency probes on /Volumes/beta and Ollama blobs
description: Timed cold stat() lookups across network volumes
resource: agentmemory://observation/obs_mwa5ptu5_e1eb263b0f9c
tags: ["stat latency", "network filesystem", "Ollama model blobs", "filesystem I/O benchmark", "commandrun"]
timestamp: 2026-11-10T03:55:09.768994+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 3
confidence: 1
---
# Summary

A performance probe used stat() with timeouts on /Volumes/beta and Ollama blob paths. All cold metadata lookups completed quickly at 10-25 ms, indicating low latency for these accesses and no observed hangs.

## Facts
- Probed /Volumes/beta, described as same pool different share; first entry was 3cl and stat returned OK in 0.010s real (0.002s user, 0.006s sys).
- Probed nested Ollama dataset at /Volumes/ai/ollama/.ollama/models/blobs with 3 cold stats.
- Ollama blob1 stat OK in 0.025s real (0.003s user, 0.013s sys).
- Ollama blob2 stat OK in 0.010s real (0.002s user, 0.006s sys).
- Ollama blob3 stat OK in 0.010s real (0.002s user, 0.006s sys).
- Command exit code was 0 with no error; all stat operations completed without timeout or HANG.

## Concepts
- stat latency
- network filesystem
- Ollama model blobs
- filesystem I/O benchmark

## Files
- `/Volumes/beta`
- `/Volumes/ai/ollama/.ollama/models/blobs`

_Importance: 3 · Confidence: 1_
