---
type: CommandRun
title: Validate opencode.jsonc MCP configuration
description: Running Python script to check JSONC compliance and MCP schema
resource: agentmemory://observation/obs_mrtm5g4j_7eb1288e9659
tags: ["JSONC parsing", "MCP configuration", "schema validation", "commandrun"]
timestamp: 2026-07-20T19:24:18.016761+00:00
source: agentmemory
session_id: 20260720_141942_a3ced1
importance: 5
confidence: 1
---
# Summary

An attempt was made to validate the MCP configuration in opencode.jsonc against the McpLocalConfig schema. The validation failed during the JSON parsing stage due to an invalid control character in the configuration file.

## Facts
- Target file: /Users/davec/.config/opencode/opencode.jsonc
- The script attempted to strip comments and parse the file as JSON
- Parsing failed with JSONDecodeError: Invalid control character at line 2 column 21

## Concepts
- JSONC parsing
- MCP configuration
- schema validation

## Files
- `/Users/davec/.config/opencode/opencode.jsonc`

_Importance: 5 · Confidence: 1_
