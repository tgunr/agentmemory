---
type: CommandRun
title: Hugging Face token and HF_HOME configuration discovered
description: Terminal command inspected HF cache token files and environment variable
resource: agentmemory://observation/obs_mtomok1s_4a3441d6e018
tags: ["Hugging Face authentication", "HF_HOME environment variable", "API token storage", "commandrun"]
timestamp: 2026-09-05T16:59:43.354829+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 5
confidence: 1
---
# Summary

A terminal command checked the local Hugging Face authentication state by reading the token file, stored_tokens file, and the HF_HOME environment variable. It found an active HF token stored both in ~/.cache/huggingface/token and under the [Mistral] section of stored_tokens, and confirmed HF_HOME points to /Volumes/AI/cache/huggingface. This matters because it establishes where HF credentials and cache reside for any downstream model download or inference operations.

## Facts
- Command exited with code 0 and no error
- ~/.cache/huggingface/token contains a partially masked Hugging Face token (hf_MeE...xBuZ)
- ~/.cache/huggingface/stored_tokens contains a [Mistral] section with hf_token set to the same masked token
- launchctl getenv HF_HOME returns /Volumes/AI/cache/huggingface

## Concepts
- Hugging Face authentication
- HF_HOME environment variable
- API token storage

## Files
- `~/.cache/huggingface/token`
- `~/.cache/huggingface/stored_tokens`

_Importance: 5 · Confidence: 1_
