---
type: CommandRun
title: Verify Hugging Face cache synchronization
description: Comparing local cache blobs with external volume storage
resource: agentmemory://observation/obs_mtspch7o_6f76e8de7a44
tags: ["Hugging Face cache", "file synchronization", "data integrity check", "commandrun"]
timestamp: 2026-09-08T13:25:23.354229+00:00
source: agentmemory
session_id: 20260908_080657_4397c7
importance: 4
confidence: 1
---
# Summary

The user ran a shell script to verify that large model blobs in the local Hugging Face cache are correctly mirrored on the /Volumes/AI/ external drive. The verification shows that data blobs are intact, with only metadata/lock files being unique to the local source.

## Facts
- Checked specific models: HTDemucs, bge-small-en-v1.5, Qwen3.5-4B-MLX-4bit, and Qwen3.5-9B-4bit.
- All large blob files matched in size between <~/.cache/huggingface/hub< and </Volumes/AI/cache/huggingface/hub<.
- Differences found consist primarily of .lock files located in the ./.locks/ directory.

## Concepts
- Hugging Face cache
- file synchronization
- data integrity check

## Files
- `~/.cache/huggingface/hub`
- `/Volumes/AI/cache/huggingface/hub`

_Importance: 4 · Confidence: 1_
