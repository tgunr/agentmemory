---
type: discovery
title: Search for filesystem manipulation tools
description: Querying MCP tool definitions for file and directory operations
resource: agentmemory://observation/obs_mt7b2dai_187763a430ef
tags: ["MCP server", "filesystem operations", "desktop_commander", "directory listing", "discovery"]
timestamp: 2026-08-24T14:02:27.399577+00:00
source: agentmemory
session_id: 20260824_083600_abf6e8
importance: 3
confidence: 1
---
# Summary

The agent searched for tools related to reading files and listing directories. It identified the Desktop Commander MCP server as the primary source for advanced filesystem operations like recursive directory listing and resource reading.

## Facts
- Found 'mcp__desktop_commander__list_directory' for detailed file/directory listings using [FILE] and [DIR] prefixes.
- Found 'mcp__desktop_commander__read_resource' for reading resources via URI.
- Found 'mcp__desktop_commander__create_directory' for creating nested directories using absolute paths.
- Found 'mcp__basic_memory__list_directory' as an alternative memory-based listing tool.

## Concepts
- MCP server
- filesystem operations
- desktop_commander
- directory listing

_Importance: 3 · Confidence: 1_
