---
type: Search
title: Found turboquant8 config entries in Hermes profile
description: Searched develop config.yaml for turboquant8|tq08|tq08-stop patterns
resource: agentmemory://observation/obs_mt9uwylg_5f19cc33d5cc
tags: ["configuration file search", "Hermes profile config", "turboquant8", "search"]
timestamp: 2026-08-26T08:53:39.745402+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 2
confidence: 1
---
# Summary

A file search was performed against the Hermes develop profile configuration to locate turboquant8-related entries. The search returned six matches in config.yaml, revealing a top-level turboquant8 section and two command definitions (tq08 and tq08-stop) that invoke a shell script for starting and stopping the TurboQuant MLX workload.

## Facts
- Searched /Users/davec/.hermes/profiles/develop/config.yaml for pattern turboquant8|tq08|tq08-stop
- Found 6 matches across 2 configuration blocks
- Lines 89-93 define turboquant8 section with name: turboquant8
- Lines 665-670 define tq08 and tq08-stop commands referencing /Users/davec/MCP_Local/turboquant-mlx-work/tq08.sh
- tq08 command runs the script with start argument; tq08-stop uses stop argument

## Concepts
- configuration file search
- Hermes profile config
- turboquant8

## Files
- `/Users/davec/.hermes/profiles/develop/config.yaml`

_Importance: 2 · Confidence: 1_
