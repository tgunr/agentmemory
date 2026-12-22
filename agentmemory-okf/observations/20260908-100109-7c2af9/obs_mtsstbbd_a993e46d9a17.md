---
type: Error
title: Memory write failed: capacity limit exceeded
description: post_tool_call hook for memory tool targeting user memory
resource: agentmemory://observation/obs_mtsstbbd_a993e46d9a17
tags: ["memory capacity limit", "Ollama local model configuration", "error"]
timestamp: 2026-09-08T15:02:27.716101+00:00
source: agentmemory
session_id: 20260908_100109_7c2af9
importance: 4
confidence: 1
---
# Summary

A memory update operation failed because adding the new text about local Ollama models would push memory usage to 1,463 characters, exceeding the 1,375 character limit. Current usage is 1,241/1,375 across four existing entries covering skill naming conventions, 3D printing, user network setup, and git branch practices. The operation must remove or shorten entries before retrying.

## Facts
- Operation attempted to update local models text in user memory
- Failure reason: memory would be 1,463/1,375 chars, over the limit
- Current memory usage: 1,241/1,375 chars across 4 entries
- New content described Ollama served by com.davec.ollama-lan launchd agent, net.polymicro.ollama disabled, models via /tq8,/tq14,/tq27, default model qwen2.5-0.8B-BF16
- Existing entries cover skill naming, 3D printing, user davec macOS network config, and git branch `local` workflow

## Concepts
- memory capacity limit
- Ollama local model configuration

## Files
- `memory`

_Importance: 4 · Confidence: 1_
