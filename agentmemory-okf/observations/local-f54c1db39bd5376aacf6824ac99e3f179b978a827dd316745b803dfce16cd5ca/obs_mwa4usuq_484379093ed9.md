---
type: CommandRun
title: SMB performance testing timed out
description: Measuring file stats and manifest read latency over SMB
resource: agentmemory://observation/obs_mwa4usuq_484379093ed9
tags: ["SMB performance", "I/O latency", "stat storm", "Ollama model storage", "commandrun"]
timestamp: 2026-11-10T03:31:02.155700+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 5
confidence: 1
---
# Summary

The command to benchmark SMB performance for Ollama model storage failed due to a timeout. The high latency suggests a 'stat storm' or slow manifest processing over the network mount.

## Facts
- Attempted to count 422 blobs in /Volumes/AI/ollama/.ollama/models/blobs
- Attempted to cat and count bytes of 64 manifests in /Volumes/AI/ollama/.ollama/models/manifests
- Command timed out after 300 seconds (Exit code 124)

## Concepts
- SMB performance
- I/O latency
- stat storm
- Ollama model storage

## Files
- `/Volumes/AI/ollama/.ollama/models/blobs`
- `/Volumes/AI/ollama/.ollama/models/manifests`

_Importance: 5 · Confidence: 1_
