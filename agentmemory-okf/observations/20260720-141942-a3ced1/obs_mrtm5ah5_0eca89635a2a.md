---
type: file_edit
title: Update opencode.jsonc configuration schema
description: Standardizing MCP tool definitions and environment variable keys
resource: agentmemory://observation/obs_mrtm5ah5_0eca89635a2a
tags: ["MCP configuration", "JSONC schema update", "Model Context Protocol", "file_edit"]
timestamp: 2026-07-20T19:24:10.695358+00:00
source: agentmemory
session_id: 20260720_141942_a3ced1
importance: 5
confidence: 1
---
# Summary

The configuration file was updated to align with a new schema requirement for MCP tool definitions. This includes wrapping commands in arrays, explicitly defining the "local" type, and renaming the environment variable key from "env" to "environment".

## Facts
- Changed "comfyui" command from a string to an array: ["comfyui-mcp"]
- Added "type": "local" to the "comfyui" configuration
- Renamed "env" key to "environment" in the "mcp-router" configuration

## Concepts
- MCP configuration
- JSONC schema update
- Model Context Protocol

## Files
- `/Users/davec/.config/opencode/opencode.jsonc`

_Importance: 5 · Confidence: 1_
