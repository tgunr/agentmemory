---
type: CommandRun
title: Verified HuggingFace cache sync from ~/.cache to /Volumes/AI
description: Diffed source vs destination hub; checked missing models and disk space
resource: agentmemory://observation/obs_mtspcsb9_d4fcc04249e0
tags: ["HuggingFace cache migration", "diff verification", "model cache sync", "disk usage", "lock files", "commandrun"]
timestamp: 2026-09-08T13:25:37.731173+00:00
source: agentmemory
session_id: 20260908_080657_4397c7
importance: 5
confidence: 1
---
# Summary

Checked whether the HuggingFace model cache under ~/.cache/huggingface/hub was fully mirrored to /Volumes/AI/cache/huggingface/hub. The diff shows no source-only model weight files; only transient .lock files, .no_exist markers, and tree/snapshot metadata for Qwen3.5-9B-4bit remain unmatched. Also confirmed the OpenPipe Qwen3-14B and Qwen2.5-14B repos are not present in destination, and the SAMBA mount has 623Gi free.

## Facts
- Source-only files (excluding .locks) are limited to: BAAI--bge-small-en-v1.5 .no_exist entries (added_tokens.json, chat_template.jinja), rapid-mlx-mirror .lock files for Qwen3.5-4B-MLX-4bit and Qwen3.5-9B-4bit, plus Qwen3.5-9B-4bit snapshots/.../.gitattributes and trees/...json
- Source hub top-level contains models: adefossez--HTDemucs, BAAI--bge-small-en-v1.5, mlx-community--Qwen3.5-4B-MLX-4bit, mlx-community--Qwen3.5-9B-4bit, plus .locks and CACHEDIR.TAG
- Destination does NOT contain models--OpenPipe--Qwen3-14B-Instruct or models--Qwen--Qwen2.5-14B-Instruct
- Disk: //davec@SAMBA/ai is 1.2Ti total, 579Gi used, 623Gi available (49% used)
- Command exit code 0
- The sync appears complete: all real files in source exist in destination, with remaining diffs being metadata lock/tree/no_exist artifacts

## Concepts
- HuggingFace cache migration
- diff verification
- model cache sync
- disk usage
- lock files

## Files
- `~/.cache/huggingface/hub`
- `/Volumes/AI/cache/huggingface/hub`
- `~/.cache/huggingface/hub/models--mlx-community--Qwen3.5-9B-4bit/snapshots/8b2b98c00a6b4d291155e4890773ca8f769aee53/.gitattributes`
- `~/.cache/huggingface/hub/models--mlx-community--Qwen3.5-9B-4bit/trees/8b2b98c00a6b4d291155e4890773ca8f769aee53.json`

_Importance: 5 · Confidence: 1_
