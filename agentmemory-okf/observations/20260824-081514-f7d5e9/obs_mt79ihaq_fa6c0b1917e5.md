---
type: discovery
title: mcp__desktop_commander__start_search tool description retrieved
description: post_tool_call hook for tool_describe
resource: agentmemory://observation/obs_mt79ihaq_fa6c0b1917e5
tags: ["file search", "content search", "regex pattern matching", "literal search", "desktop commander MCP", "discovery"]
timestamp: 2026-08-24T13:18:59.854474+00:00
source: agentmemory
session_id: 20260824_081514_f7d5e9
importance: 3
confidence: 1
---
# Summary

A tool_describe call returned the full specification for mcp__desktop_commander__start_search, a streaming search tool that progressively returns results. It supports searching by file name or file content, with regex by default and optional literal mode for patterns containing special characters. Case-insensitive search is enabled by default, and early termination applies to file searches.

## Facts
- Tool name: mcp__desktop_commander__start_search
- Supports searchType=\"files\" for filename matching and searchType=\"content\" for text inside files
- Default pattern matching is regex (literalSearch=false); literalSearch=true for exact string matching with special characters
- ignoreCase defaults to true for both file names and content
- earlyTermination defaults to true for file searches and false for content searches
- Parameters: pattern, literalSearch, filePattern, ignoreCase, earlyTermination
- For ambiguous queries, recommended to run file and content searches in parallel

## Concepts
- file search
- content search
- regex pattern matching
- literal search
- desktop commander MCP

_Importance: 3 · Confidence: 1_
