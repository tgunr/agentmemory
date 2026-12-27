---
type: CommandRun
title: Plan Qwen3-8B-Instruct model failed with Hugging Face 401
description: Header-only plan command and disk usage check
resource: agentmemory://observation/obs_mt93asa7_f78053c6dddc
tags: ["Hugging Face authentication", "model planning", "disk capacity", "commandrun"]
timestamp: 2026-08-25T20:00:35.499738+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 3
confidence: 1
---
# Summary

The model planning command could not fetch Qwen/Qwen3-8B-Instruct metadata because Hugging Face rejected the request as unauthorized or nonexistent. The disk check shows roughly 99 GiB free, so capacity is not the immediate blocker.

## Facts
- Command used /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python -m turboquant_mlx.plan --model Qwen/Qwen3-8B-Instruct
- Hugging Face returned 401 Client Error: repository not found for Qwen/Qwen3-8B-Instruct config.json
- Error suggested authentication may be required or repo ID may be incorrect
- Disk /Users/davec has 1.8Ti total, 1.7Ti used, 99Gi available at 95% capacity

## Concepts
- Hugging Face authentication
- model planning
- disk capacity

## Files
- `/Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python`

_Importance: 3 · Confidence: 1_
