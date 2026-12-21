---
type: CommandRun
title: All 11 large GGUF blobs not referenced by any Ollama manifest
description: Grep of ~/.ollama/models/manifests/ found no owner for any large blob
resource: agentmemory://observation/obs_msbx47y0_52e89c0dab46
tags: ["Ollama blob storage", "GGUF model files", "manifest digest mapping", "orphaned model blobs", "disk space reclamation", "commandrun"]
timestamp: 2026-08-02T14:51:07.701548+00:00
source: agentmemory
session_id: 20260802_094845_1a983a
importance: 5
confidence: 1
---
# Summary

A mapping script attempted to determine which Ollama models own each of 11 large GGUF blobs, but none of the blob digests appear in any manifest file. This strongly suggests the blobs are orphaned cache data that could be reclaimed, though alternative explanations include manifests stored under a non-default models path or incomplete manifest reads. Follow-up should verify no alternate manifest location exists before deleting blobs.

## Facts
- Command looped over 11 large GGUF blob files under the Ollama models directory, grepping ~/.ollama/models/manifests/ for each digest.
- Every one of the 11 blobs returned "NOT FOUND in any manifest": 95adf74b, f5ee307a, a8f5bb41, 1194192c, f5127313, cfce48ca, b3a2c9a8, e7b273f9, 22a849aa, a8cc1361, f1bccae1.
- Each blob was also intended to be validated as an ollama.image.model layer via a Python JSON parse of the manifest layers.
- Exit code 0, no errors; grep redirect stderr to /dev/null suppressed any permission issues.
- Implies these blobs are orphaned/unreferenced residue (e.g., deleted models, interrupted pulls, or blobs pulled by a different OLLAMA_MODELS path).

## Concepts
- Ollama blob storage
- GGUF model files
- manifest digest mapping
- orphaned model blobs
- disk space reclamation

## Files
- `~/.ollama/models/manifests/`

_Importance: 5 · Confidence: 1_
