---
type: CommandRun
title: HuggingFace token file size and CLI whoami check
description: Verified HF token file at ~/.cache/huggingface/token and ran hf auth whoami with overridden HF_HOME
resource: agentmemory://observation/obs_mtompp4n_33996e264e46
tags: ["HuggingFace authentication", "hf CLI", "token file", "commandrun"]
timestamp: 2026-09-05T17:00:36.595625+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 3
confidence: 1
---
# Summary

Checked the raw byte size of the HuggingFace token file and attempted to validate it using `hf auth whoami` with an alternate HF_HOME path. The whoami output was truncated to "tgunr" by head, so full authentication status is unconfirmed.

## Facts
- Token file /Users/davec/.cache/huggingface/token is 37 bytes
- HF_HOME was set to /Volumes/AI/cache/huggingface for the whoami check
- `hf auth whoami` returned partial output "tgunr" before head truncation
- Command completed with exit code 0

## Concepts
- HuggingFace authentication
- hf CLI
- token file

## Files
- `~/.cache/huggingface/token`

_Importance: 3 · Confidence: 1_
