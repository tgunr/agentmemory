---
type: CommandRun
title: Compression threshold verification via hermes script
description: python3 /tmp/hermes-verify-thresh.py
resource: agentmemory://observation/obs_muqidwtl_397b73b027ca
tags: ["compression threshold", "context window management", "token budget", "commandrun"]
timestamp: 2026-10-02T05:14:42.919296+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 5
confidence: 1
---
# Summary

A verification script confirmed the current compression threshold is set to 1.5 (150%), which delays compression until 85% of the context window (~16 requests), far later than the default 0.5 threshold (50%, ~9 requests). This configuration is relevant because sessions can accumulate 850,000 tokens of context, with single requests at that depth costing around 902,910 input tokens.

## Facts
- Current compression.threshold = 1.5 (150%), causing compression to fire at 850,000 tokens (85% of window)
- At threshold 1.5, approximately 16 requests occur before compression triggers
- Default threshold 0.5 fires at 500,000 tokens (50% of window), ~9 requests before compress
- Aggressive threshold 0.35 fires at 350,000 tokens (35% of window), ~7 requests before compress
- Sessions can reach 850,000 tokens; one request at that depth = 902,910 input tokens
- Command exited with code 0 and no errors

## Concepts
- compression threshold
- context window management
- token budget

## Files
- `/tmp/hermes-verify-thresh.py`

_Importance: 5 · Confidence: 1_
