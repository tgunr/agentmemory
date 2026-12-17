---
type: CommandRun
title: Check HF processes and cache status
description: Auditing running AI processes and Hugging Face cache locations
resource: agentmemory://observation/obs_mtspbx7t_d07ddeeb057a
tags: ["Ollama", "Hugging Face cache", "model snapshots", "llama-server", "commandrun"]
timestamp: 2026-09-08T13:24:57.404122+00:00
source: agentmemory
session_id: 20260908_080657_4397c7
importance: 3
confidence: 1
---
# Summary

The user ran a diagnostic command to identify active LLM/ML processes and inspect the state of Hugging Face model caches. This confirms that Ollama is operational and that specific model snapshots for HTDemucs are present in both the local cache and the external /Volumes/AI volume.

## Facts
- Ollama is running with a llama-server instance on port 61506 using a model from /Volumes/AI/ollama/
- Standard ollama serve process is also active (PID 20501)
- Hugging Face cache (~/.cache/huggingface/hub) is using 8.6G of space
- HTDemucs model snapshots exist in both ~/.cache/huggingface and /Volumes/AI/cache/huggingface

## Concepts
- Ollama
- Hugging Face cache
- model snapshots
- llama-server

## Files
- `/Users/davec/.cache/huggingface/hub`
- `/Volumes/AI/cache/huggingface/hub/models--adefossez--HTDemucs/snapshots/`

_Importance: 3 · Confidence: 1_
