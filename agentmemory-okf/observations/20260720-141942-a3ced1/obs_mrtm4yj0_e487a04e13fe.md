---
type: Search
title: Search MCP configuration patterns in schema
description: Searching /tmp/opencode_schema.json for Model Context Protocol definitions
resource: agentmemory://observation/obs_mrtm4yj0_e487a04e13fe
tags: ["Model Context Protocol (MCP)", "JSON Schema", "Server Configuration", "search"]
timestamp: 2026-07-20T19:23:55.192867+00:00
source: agentmemory
session_id: 20260720_141942_a3ced1
importance: 6
confidence: 1
---
# Summary

The search identified the structural definition of MCP (Model Context Protocol) servers within the opencode schema. This confirms the expected format for configuring local and remote MCP server connections, including necessary fields like command, env, and headers.

## Facts
- The schema defines MCP server configurations including 'type', 'command', 'args', 'env', 'url', and 'headers'.
- Required fields for an MCP server configuration are 'type' and 'command'.
- The schema supports both local (command-based) and remote (URL-based) server types.
- Server configurations include an 'enabled' boolean flag and 'env' array/object for environment variables.

## Concepts
- Model Context Protocol (MCP)
- JSON Schema
- Server Configuration

## Files
- `/tmp/opencode_schema.json`

_Importance: 6 · Confidence: 1_
