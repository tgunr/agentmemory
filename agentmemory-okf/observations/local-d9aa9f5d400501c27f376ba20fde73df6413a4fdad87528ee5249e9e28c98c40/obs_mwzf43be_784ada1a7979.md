---
type: CommandRun
title: Memory write failed: exceeded 4,096 char limit
description: post_tool_call hook, task ca0885e8-d76c-4a00-9562-7c013453ffac
resource: agentmemory://observation/obs_mwzf43be_784ada1a7979
tags: ["memory compression", "memory limit", "all-or-nothing batch", "メモリ圧縮", "commandrun"]
timestamp: 2026-11-27T20:12:26.186894+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 5
confidence: 1
---
# Summary

A memory write batch with two removals and one addition was rejected because the resulting memory size would exceed the 4,096 character limit by 14 characters. Since the batch is transactional, none of the changes were applied. The user must shorten or remove additional stale entries before retrying.

## Facts
- Memory batch write failed: 4,110/4,096 chars required, need to free at least 14 more chars
- Current memory usage: 4,030/4,096 chars
- Batch is all-or-nothing: no operations were applied
- 3 operations attempted: remove Abacus.ai API entry, remove pve.local local LLM entry, add macOS TCC entry
- Error returned after 8ms duration

## Concepts
- memory compression
- memory limit
- all-or-nothing batch
- メモリ圧縮

## Files
- `memory`

_Importance: 5 · Confidence: 1_
