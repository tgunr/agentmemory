---
type: discovery
title: Inspect TurboQuant service configuration and model state
description: Reviewing launchd plist, server script, and current model marker
resource: agentmemory://observation/obs_mupvkd0d_4865deef5885
tags: ["launchd plist", "MLX model serving", "model switching mechanism", "bash wrapper script", "discovery"]
timestamp: 2026-10-01T18:35:52.667405+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 5
confidence: 1
---
# Summary

Investigated the background service mechanism for TurboQuant. Discovered that a bash script acts as a model-agnostic wrapper that reads a marker file to determine which MLX model to serve on port 8000.

## Facts
- The LaunchAgent 'com.turboquant.serve' runs '/Users/davec/MCP_Local/turboquant-mlx-work/turboquant-serve.sh'
- The current active model is set via marker file at '/Users/davec/.hermes/turboquant-current-model'
- Current marker value: '/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4'
- The server script uses 'turboquant_mlx.serve' for non-27B models and 'turboquant_mlx.serve_vlm' for 27B models
- The script runs within a virtual environment located at '/Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python'

## Concepts
- launchd plist
- MLX model serving
- model switching mechanism
- bash wrapper script

## Files
- `/Users/davec/Library/LaunchAgents/com.turboquant.serve.plist.disabled-20260827`
- `/Users/davec/MCP_Local/turboquant-mlx-work/turboquant-serve.sh`
- `/Users/davec/.hermes/turboquant-current-model`

_Importance: 5 · Confidence: 1_
