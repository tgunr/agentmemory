---
type: discovery
title: Explore OpenWarp configuration and MCP settings
description: Listing directory structure and MCP configuration in ~/work/OpenWarp
resource: agentmemory://observation/obs_mxort4bm_53858f28042d
tags: ["Model Context Protocol", "MCP servers", "YAML workflows", "nextest", "discovery"]
timestamp: 2026-12-15T14:02:03.682637+00:00
source: agentmemory
session_id: local-8ac1c92c2489f843100d4d2e088f862fa0317ad277153f7e1840de6ea12a9cb5
importance: 3
confidence: 1
---
# Summary

The user executed a directory listing and configuration check in the OpenWarp workspace. This revealed the existence of workflow automation scripts and the Model Context Protocol (MCP) setup for GitHub integration.

## Facts
- .config/nextest.toml exists
- .warp/workflows contains various YAML automation files (e.g., build_image_and_start_container_for_ssh_testing.yaml, run_unit_test.yaml)
- .mcp.json is configured with a GitHub MCP server using npx @modelcontextprotocol/server-github
- .warp/skills directory is present

## Concepts
- Model Context Protocol
- MCP servers
- YAML workflows
- nextest

## Files
- `~/work/OpenWarp/.mcp.json`
- `~/work/OpenWarp/.config/nextest.toml`
- `~/work/OpenWarp/.warp/workflows/`

_Importance: 3 · Confidence: 1_
