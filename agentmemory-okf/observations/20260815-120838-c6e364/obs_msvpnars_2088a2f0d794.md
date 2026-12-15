---
type: CommandRun
title: Remove Qwen3.8 model cache to free disk space
description: Cleanup of HuggingFace model directory
resource: agentmemory://observation/obs_msvpnars_2088a2f0d794
tags: ["disk space management", "HuggingFace cache", "model cleanup", "commandrun"]
timestamp: 2026-08-16T11:17:24.409387+00:00
source: agentmemory
session_id: 20260815_120838_c6e364
importance: 3
confidence: 1
---
# Summary

The user executed a command to remove a large Qwen3.8 model snapshot from the HuggingFace cache to mitigate disk space pressure. Despite the deletion, the boot disk remains at 99% utilization with only 21Gi available.

## Facts
- Deleted directory: ~/.cache/huggingface/hub/models--Qwen--Qwen3.8-27B
- Current disk usage on /System/Volumes/Data: 99% (21Gi free)
- The operation was flagged for recursive delete but auto-approved

## Concepts
- disk space management
- HuggingFace cache
- model cleanup

## Files
- `~/.cache/huggingface/hub/models--Qwen--Qwen3.8-27B`

_Importance: 3 · Confidence: 1_
