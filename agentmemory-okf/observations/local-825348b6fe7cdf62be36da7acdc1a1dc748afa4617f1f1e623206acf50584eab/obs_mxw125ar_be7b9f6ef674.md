---
type: FileRead
title: README egress table and network cache error documentation
description: freefall project README.md lines 505-550
resource: agentmemory://observation/obs_mxw125ar_be7b9f6ef674
tags: ["documentation reading", "data egress/privacy", "offline model caching", "freefall models", "fileread"]
timestamp: 2026-12-20T15:55:24.627303+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 3
confidence: 1
---
# Summary

Read sections of the freefall README.md documenting the network cache write failure error and the data egress/privacy table, revealing what information is shared with cloud models versus kept local on the Mac.

## Facts
- Command searched README.md for "models --provider", "catalog", or "Vercel" and printed lines 505-520
- Line 550 explains `network (cache write failed)` in `freefall models`: the catalog folder under configured `data_dir` must be writable, then retry with `--refresh`
- Egress table documents data shared with user model (OpenRouter, OpenAI, Anthropic, Google, DeepSeek): newest frame, task, accessibility text, notes — once per planning turn
- Live model (Google default, or OpenAI) receives voice and screen at ~1 frame/second while Live is on
- DeepSeek push-to-talk audio sends no OpenAI key and requires no Mac speech model selection
- Local model keeps all data on the Mac; Settings > Privacy switches between whole screen and Private mode

## Concepts
- documentation reading
- data egress/privacy
- offline model caching
- freefall models

## Files
- `/Users/davec/Work/freefall/README.md`

_Importance: 3 · Confidence: 1_
