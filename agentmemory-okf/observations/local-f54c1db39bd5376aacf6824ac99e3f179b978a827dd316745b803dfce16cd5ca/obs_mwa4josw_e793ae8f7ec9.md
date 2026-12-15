---
type: discovery
title: Ollama storage and disk configuration audit
description: Investigating model storage location and disk usage
resource: agentmemory://observation/obs_mwa4josw_e793ae8f7ec9
tags: ["Ollama model storage", "SAMBA network mount", "disk usage analysis", "filesystem topology", "discovery"]
timestamp: 2026-11-10T03:22:23.677321+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 5
confidence: 1
---
# Summary

The user performed a diagnostic check of the Ollama model storage system. Results confirm that models are residing on an external SAMBA share rather than the local filesystem, which explains the large disk usage on the network volume.

## Facts
- Ollama models are stored on a network mount at /Volumes/AI/ollama
- The models directory (/Volumes/AI/ollama/.ollama/models) consumes 370G
- There are 64 manifests and 422 blobs in the Ollama directory
- The local ~/.ollama/models directory is empty (0B)
- The /Volumes/ai mount is a SAMBA share (//davec@SAMBA/ai) with 1.1Ti available

## Concepts
- Ollama model storage
- SAMBA network mount
- disk usage analysis
- filesystem topology

## Files
- `/Volumes/AI/ollama/.ollama/models`
- `~/.ollama/models`

_Importance: 5 · Confidence: 1_
