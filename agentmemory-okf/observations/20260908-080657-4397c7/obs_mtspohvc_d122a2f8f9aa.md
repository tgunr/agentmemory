---
type: CommandRun
title: Migrated HuggingFace cache to /Volumes/AI via rsync and symlink
description: Consolidated ~/.cache/huggingface into external volume and replaced it with symlink
resource: agentmemory://observation/obs_mtspohvc_d122a2f8f9aa
tags: ["HuggingFace cache migration", "symlink replacement", "rsync incremental merge", "disk space reclamation", "external volume storage", "commandrun"]
timestamp: 2026-09-08T13:34:44.078611+00:00
source: agentmemory
session_id: 20260908_080657_4397c7
importance: 5
confidence: 1
---
# Summary

The HuggingFace model cache was merged from the local home directory into /Volumes/AI/cache/huggingface using a non-destructive rsync, then the original path was deleted and replaced with a symlink to the external volume. This reclaims local disk space while keeping all ML model paths and tooling (~/.cache/huggingface) working unchanged.

## Facts
- Source: $HOME/.cache/huggingface (~/Users/davec/.cache/huggingface); destination: /Volumes/AI/cache/huggingface
- rsync -a --stats (no --delete) transferred 239 files; total file size 9,355,757,105 B; transferred 99,113,588 B (rest already present at dest)
- Destination after sync: 125G, with hub models including models--adefossez--HTDemucs, models--BAAI--bge-small-en-v1.5, models--mlx-community--Qwen3.5-4B-MLX-4bit, models--mlx-community--Qwen3.5-9B-4bit, models--Qwen--Qwen3.8-27B
- Pre-flight verified both dirs exist and SRC was not already a symlink
- Removed source with rm -rf, then created symlink: /Users/davec/.cache/huggingface -> /Volumes/AI/cache/huggingface
- Symbolic link verified via readlink and ls $SRC/hub/ (6 hub entries readable through symlink)
- Local root disk after operation: /dev/disk3s1s1 1.8Ti total, 12Gi used, 23Gi available, 34% capacity
- Exit code 0; recursive delete auto-approved by smart approval

## Concepts
- HuggingFace cache migration
- symlink replacement
- rsync incremental merge
- disk space reclamation
- external volume storage

## Files
- `/Users/davec/.cache/huggingface`
- `/Volumes/AI/cache/huggingface`

_Importance: 5 · Confidence: 1_
