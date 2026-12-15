---
type: FileRead
title: Read JSON Schema for MCP Configuration
description: Inspecting /tmp/opencode_schema.json
resource: agentmemory://observation/obs_mrtm51zh_489111c5a60e
tags: ["JSON Schema", "MCP (Model Context Protocol)", "Server Configuration", "fileread"]
timestamp: 2026-07-20T19:23:59.691574+00:00
source: agentmemory
session_id: 20260720_141942_a3ced1
importance: 5
confidence: 1
---
# Summary

The agent read a portion of the JSON schema defining the configuration structure for Model Context Protocol (MCP) servers. This reveals how local MCP server connections are structured, including commands, working directories, and environment variables.

## Facts
- McpLocalConfig schema requires 'type' (enum: ['local']) and 'command' (array of strings).
- McpLocalConfig supports 'cwd', 'environment' (object with string values), 'enabled', and 'timeout' (integer in ms).
- Default timeout for MCP server requests is 5000ms.
- Schema defines MbitOAuthConfig starting at line 595.

## Concepts
- JSON Schema
- MCP (Model Context Protocol)
- Server Configuration

## Files
- `/tmp/opencode_schema.json`

_Importance: 5 · Confidence: 1_
