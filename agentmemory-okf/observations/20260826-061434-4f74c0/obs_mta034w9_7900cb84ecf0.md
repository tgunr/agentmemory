---
type: Search
title: Search found quick_commands in hermes config.yaml files
description: Searched /Users/davec/.hermes/profiles for config.yaml matching quick_commands|tq|tg
resource: agentmemory://observation/obs_mta034w9_7900cb84ecf0
tags: ["YAML configuration search", "turboquant MLX model switching", "quick_commands", "設定ファイル検索", "search"]
timestamp: 2026-08-26T11:18:25.927432+00:00
source: agentmemory
session_id: 20260826_061434_4f74c0
importance: 3
confidence: 1
---
# Summary

A search across Hermes profile config.yaml files located quick_commands and turboquant-related configuration. The systems profile defines executable quick commands for switching turboquant MLX model sizes (8, 14, 27, stop), while the develop profile configures the turboquant model provider and default Qwen3 27B model. Results were truncated at 225 total matches.

## Facts
- Tool: search_files, context=2, file_glob=config.yaml, pattern=quick_commands|tq|tg
- Total matches: 225, results truncated
- Match 1: /Users/davec/.hermes/profiles/systems/config.yaml contains quick_commands section (lines 602-664) with routes and tq08/tq14/tq27/tq-stop exec commands using tq_switch.sh in /Users/davec/MCP_Local/turboquant-mlx-work/
- Match 2: /Users/davec/.hermes/profiles/develop/config.yaml contains turboquant model configs (default model Qwen3.8-27B-tq4-g64, provider turboquant at 127.0.0.1:8000/v1)
- Both files also define catgirl personalities with anime/cat-like speech patterns

## Concepts
- YAML configuration search
- turboquant MLX model switching
- quick_commands
- 設定ファイル検索

## Files
- `/Users/davec/.hermes/profiles/systems/config.yaml`
- `/Users/davec/.hermes/profiles/develop/config.yaml`

_Importance: 3 · Confidence: 1_
