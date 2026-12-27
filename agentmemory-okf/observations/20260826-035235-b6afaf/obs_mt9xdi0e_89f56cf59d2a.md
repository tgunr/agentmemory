---
type: CommandRun
title: Deleted Qwen models from HuggingFace cache
description: Cleaned HF hub cache of 3 source model dirs, 8.5G remaining
resource: agentmemory://observation/obs_mt9xdi0e_89f56cf59d2a
tags: ["HuggingFace cache cleanup", "rm -rf recursive delete", "HF hub model storage", "commandrun"]
timestamp: 2026-08-26T10:02:30.634435+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

Cleaned HuggingFace cache by removing three Qwen model directories (Qwen3-8B, Qwen3-14B, Qwen3.8-27B) using rm -rf. The recursive delete was flagged and auto-approved. Verification confirmed all directories were removed, leaving 8.5G in the hub cache.

## Facts
- Removed models--Qwen--Qwen3-8B, models--Qwen--Qwen3-14B, models--Qwen--Qwen3.8-27B from /Users/davec/.cache/huggingface/hub
- rm -rf command executed with exit code 0, auto-approved by smart approval
- All three directories verified removed; cache size after deletion: 8.5G
- TQ4 outputs on disk remain intact

## Concepts
- HuggingFace cache cleanup
- rm -rf recursive delete
- HF hub model storage

## Files
- `/Users/davec/.cache/huggingface/hub`

_Importance: 5 · Confidence: 1_
