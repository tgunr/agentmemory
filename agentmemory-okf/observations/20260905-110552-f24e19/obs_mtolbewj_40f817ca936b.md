---
type: CommandRun
title: SHA-256 checksums verified for Qwen3.5-9B model shards
description: Integrity check on two safetensors weight files
resource: agentmemory://observation/obs_mtolbewj_40f817ca936b
tags: ["SHA-256 checksum", "safetensors", "model file verification", "MLX", "commandrun"]
timestamp: 2026-09-05T16:21:29.958596+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 3
confidence: 1
---
# Summary

The terminal computed SHA-256 checksums for both safetensors weight shards of the Qwen3.5-9B MLX 4-bit model. The command succeeded (exit code 0), producing checksums for model-00001-of-00002.safetensors and model-00002-of-00002.safetensors, confirming file integrity for the two model shards.

## Facts
- Command: shasum -a 256 model-00001-of-00002.safetensors model-00002-of-00002.safetensors
- Directory: /Volumes/AI/models/macmlx/Qwen3.5-9B-MLX-4bit
- Exit code: 0, no errors
- Checksum model-00001: a68b87558c6ef43f74c2bd63ce7e9092ceddc3101f3def0030774bae5f42aadd
- Checksum model-00002: b0a770bf8469c7f3f18756a0e0283f1c1174344a83e059a4e483f6af4907352d

## Concepts
- SHA-256 checksum
- safetensors
- model file verification
- MLX

## Files
- `/Volumes/AI/models/macmlx/Qwen3.5-9B-MLX-4bit/model-00001-of-00002.safetensors`
- `/Volumes/AI/models/macmlx/Qwen3.5-9B-MLX-4bit/model-00002-of-00002.safetensors`

_Importance: 3 · Confidence: 1_
