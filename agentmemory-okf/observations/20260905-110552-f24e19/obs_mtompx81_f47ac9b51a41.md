---
type: CommandRun
title: Verified Hugging Face CLI authentication
description: Ran hf auth whoami with HF_HOME set to /Volumes/AI/cache/huggingface
resource: agentmemory://observation/obs_mtompx81_f47ac9b51a41
tags: ["Hugging Face CLI authentication", "HF_HOME environment variable", "commandrun"]
timestamp: 2026-09-05T17:00:47.083487+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 2
confidence: 1
---
# Summary

Ran the Hugging Face CLI authentication check to confirm the logged-in user. The command succeeded with exit code 0 and returned username "tgunr", verifying that the HF CLI is authenticated and ready to use with the specified cache directory.

## Facts
- Command: hf auth whoami, exit code 0
- Authenticated user: tgunr
- HF_HOME set to /Volumes/AI/cache/huggingface
- Output filtered to remove "User startup" messages

## Concepts
- Hugging Face CLI authentication
- HF_HOME environment variable

_Importance: 2 · Confidence: 1_
