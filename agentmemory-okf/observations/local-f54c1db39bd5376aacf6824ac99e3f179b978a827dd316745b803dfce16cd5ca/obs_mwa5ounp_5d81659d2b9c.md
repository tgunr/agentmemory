---
type: decision
title: User chose to fix pve Samba ai share for Ollama models
description: Ollama model listing hangs because the SMB/Samba share holding models is wedged
resource: agentmemory://observation/obs_mwa5ounp_5d81659d2b9c
tags: ["Ollama model storage", "SMB", "Samba share", "pve Samba", "OLLAMA_MODELS", "decision"]
timestamp: 2026-11-10T03:54:24.178476+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 7
confidence: 1
---
# Summary

The clarification was needed because Ollama model listing was blocked by a wedged SMB/Samba share at /Volumes/ai. The user chose a server-side Samba fix instead of moving or copying models locally, preserving the existing remote model storage setup.

## Facts
- Ollama itself was fine; the issue was the SAMBA share /Volumes/ai, about 370 GB, which held Ollama models and was wedged, causing model listing to hang indefinitely.
- Options offered were: move OLLAMA_MODELS to local /Volumes/1TB with 931 GB free and rsync all 63 models; copy only used models to local disk and leave the rest on SMB; fix the ai share on the server with pve Samba and leave models on SMB; or just report and let the user handle it.
- The user selected: Fix the 'ai' share on the server (pve samba) and leave models on SMB.

## Concepts
- Ollama model storage
- SMB
- Samba share
- pve Samba
- OLLAMA_MODELS

## Files
- `/Volumes/ai`
- `/Volumes/1TB`

_Importance: 7 · Confidence: 1_
