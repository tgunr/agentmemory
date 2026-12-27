---
type: CommandRun
title: Timeout checking Hermes references to cached models
description: Partial results for first two model names before 180s timeout
resource: agentmemory://observation/obs_mt93z1i8_b3309f80a2fe
tags: ["Hermes configs", "grep", "HF cached models", "TQ4 outputs", "commandrun"]
timestamp: 2026-08-25T20:19:27.197046+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 4
confidence: 1
---
# Summary

The terminal command searched Hermes configuration files for references to several Hugging Face cached models, but timed out before finishing. Only the first two model-name counts were reported; the intended checks for TQ4 output directories were not reached.

## Facts
- Command exited 124 after 180s timeout
- Qwen3-14B had 67 matching files under /Users/davec/.hermes
- Qwen3.8-27B had 60 matching files under /Users/davec/.hermes
- Remaining model-name searches and TQ4 output directory checks did not complete

## Concepts
- Hermes configs
- grep
- HF cached models
- TQ4 outputs

## Files
- `/Users/davec/.hermes`

_Importance: 4 · Confidence: 1_
