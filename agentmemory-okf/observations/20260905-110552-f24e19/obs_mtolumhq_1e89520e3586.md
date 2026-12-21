---
type: file_edit
title: Add Hugging Face cache env var to bash profile
description: Patched /Users/davec/.startup/.bash_profile to set HF_HOME
resource: agentmemory://observation/obs_mtolumhq_1e89520e3586
tags: ["shell profile environment variables", "Hugging Face cache HF_HOME", "LM Studio CLI PATH setup", "bash_profile", "file_edit"]
timestamp: 2026-09-05T16:36:26.843602+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 4
confidence: 1
---
# Summary

A patch appended a Hugging Face cache configuration to the user's bash profile, directing the model cache to /Volumes/AI/cache/huggingface. This persists the cache location for future shell sessions.

## Facts
- Patch succeeded and modified /Users/davec/.startup/.bash_profile.
- Added comment "# Hugging Face model cache on /Volumes/AI" and export HF_HOME="/Volumes/AI/cache/huggingface".
- Existing LM Studio CLI PATH export to /Users/davec/.lmstudio/bin remains before the new block.

## Concepts
- shell profile environment variables
- Hugging Face cache HF_HOME
- LM Studio CLI PATH setup
- bash_profile

## Files
- `/Users/davec/.startup/.bash_profile`

_Importance: 4 · Confidence: 1_
