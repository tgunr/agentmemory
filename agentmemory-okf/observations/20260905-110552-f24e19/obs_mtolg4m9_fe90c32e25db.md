---
type: CommandRun
title: Inspect HuggingFace cache directory
description: Attempting to list repositories in custom HF_HOME
resource: agentmemory://observation/obs_mtolg4m9_fe90c32e25db
tags: ["HuggingFace cache", "huggingface_hub", "Python AttributeError", "commandrun"]
timestamp: 2026-09-05T16:25:10.057489+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 3
confidence: 1
---
# Summary

The user attempted to audit the HuggingFace cache size and repository list using a python snippet. The script failed because it tried to access huggingface_hub.constants, which is not the correct attribute path in this version.

## Facts
- HF_HOME is set to /Volumes/AI/cache/huggingface
- huggingface_hub version is 0.34.4
- The command failed with AttributeError: No huggingface_hub attribute constants

## Concepts
- HuggingFace cache
- huggingface_hub
- Python AttributeError

## Files
- `/Volumes/AI/cache/huggingface/hub`

_Importance: 3 · Confidence: 1_
