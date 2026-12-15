---
type: discovery
title: Inspect Samba mounts and Ollama model storage
description: Checking mounted network volumes and local model blobs
resource: agentmemory://observation/obs_mtoa3w2s_3e4e4a821730
tags: ["Samba mount", "smbfs", "Ollama models", "network shares", "discovery"]
timestamp: 2026-09-05T11:07:43.774361+00:00
source: agentmemory
session_id: 20260905_055824_590819
importance: 3
confidence: 1
---
# Summary

The user inspected the system's mounted network drives to identify available storage and verified the existence of Ollama model blobs on a mounted Samba volume. This confirms the environment's access to remote data via SMB.

## Facts
- Multiple Samba (smbfs) shares are mounted under /Volumes/ from SAMBA server (davec, alpha, beta, 3cl, www, mcp, zips, design, projects, ai)
- The /Volumes/ai/ollama/.ollama/models/blobs directory contains sha256-prefixed blob files
- Mounting user is 'davec'

## Concepts
- Samba mount
- smbfs
- Ollama models
- network shares

## Files
- `/Volumes/ai/ollama/.ollama/models/blobs`

_Importance: 3 · Confidence: 1_
