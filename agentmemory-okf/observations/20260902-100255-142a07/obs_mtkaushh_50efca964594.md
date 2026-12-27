---
type: CommandRun
title: Apple Notes MCP tool schema retrieved via tool_describe
description: post_tool_call hook describing mcp__apple_mcp__notes capabilities
resource: agentmemory://observation/obs_mtkaushh_50efca964594
tags: ["Apple Notes MCP", "MCP tool schema", "tool_describe", "commandrun"]
timestamp: 2026-09-02T16:17:34.129936+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 3
confidence: 1
---
# Summary

The tool_describe hook was invoked for mcp__apple_mcp__notes, returning its parameter schema. The Apple Notes MCP tool allows searching notes by text, listing notes, and creating new notes with optional folder placement.

## Facts
- Tool mcp__apple_mcp__notes supports three operations: search, list, and create
- Search operation requires searchText parameter
- Create operation requires title and body parameters; folderName is optional and defaults to 'Claude'
- Tool description: "Search, retrieve and create notes in Apple Notes app"

## Concepts
- Apple Notes MCP
- MCP tool schema
- tool_describe

_Importance: 3 · Confidence: 1_
