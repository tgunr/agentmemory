---
type: CommandRun
title: Failed HuggingFace cache scan script
description: Attempting to list disk usage of HF models
resource: agentmemory://observation/obs_mtolg9ww_623d8846f6b8
tags: ["huggingface_hub", "cache management", "Python AttributeError", "commandrun"]
timestamp: 2026-09-05T16:25:17.222990+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 3
confidence: 1
---
# Summary

A one-liner Python script intended to audit the HuggingFace cache directory failed due to an incorrect attribute name in the huggingface_hub API. This prevents the agent from assessing disk usage of stored models.

## Facts
- Command used HF_HOME=/Volumes/AI/cache/huggingface
- Script failed with AttributeError: 'CachedRepoInfo' object has no attribute 'repo_name'
- The attribute 'repo_path' was suggested as a possible alternative

## Concepts
- huggingface_hub
- cache management
- Python AttributeError

## Files
- `/Volumes/AI/cache/huggingface/hub`

_Importance: 3 · Confidence: 1_
