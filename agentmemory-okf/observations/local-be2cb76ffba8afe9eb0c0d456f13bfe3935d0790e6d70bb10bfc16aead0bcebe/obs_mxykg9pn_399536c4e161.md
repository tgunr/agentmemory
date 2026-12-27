---
type: CommandRun
title: Grep found comfyui-mcp path in hermes config
description: Searched project path patterns in /home/davec/.hermes/config.yaml
resource: agentmemory://observation/obs_mxykg9pn_399536c4e161
tags: ["shell grep", "hermes config", "comfyui-mcp", "path configuration", "commandrun"]
timestamp: 2026-12-22T10:33:48.587192+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 3
confidence: 1
---
# Summary

A terminal grep searched the hermes config for known project path prefixes and found a single match referencing the comfyui-mcp binary at /Users/davec/.hermes/node/bin/comfyui-mcp on line 531 of /home/davec/.hermes/config.yaml. This confirms the config contains a path-based command entry for the MCP server.

## Facts
- Command: grep -n "Users/davec\|/home/projects\|/Volumes/projects" /home/davec/.hermes/config.yaml | head -30
- Match found at line 531: command: /Users/davec/.hermes/node/bin/comfyui-mcp
- Exit code 0, status ok, duration 356ms, no error

## Concepts
- shell grep
- hermes config
- comfyui-mcp
- path configuration

## Files
- `/home/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
