---
type: Observation
title: MCP Troubleshooting Skill Viewed
description: Viewing mcp-troubleshooting skill documentation
resource: agentmemory://observation/obs_mt7hiei3_bb70198287f5
tags: ["MCP troubleshooting", "SDK compatibility", "uvx MCP server pinning", "observation"]
timestamp: 2026-08-24T17:02:53.155668+00:00
source: agentmemory
session_id: 20260824_114925_3323cb
importance: 5
confidence: 1
---
# Summary

Viewed the mcp-troubleshooting skill document containing diagnostic guidance for MCP server connectivity failures and SDK compatibility issues. It covers HTTP transport errors in SDK versions 1.12-1.23, SDK version compatibility matrix, and version skew fixes when uvx/npx MCP servers fail with ToolAnnotations/list_tools errors due to newer mcp SDK removing deprecated APIs.

## Facts
- MCP SDK versions 1.12.x to 1.23.x have a deprecated HTTP client that rejects the 'verify' keyword argument
- Fix for SSL verification error: upgrade MCP SDK to 1.24.0+ with pip install 'mcp>=1.24.0'
- Newer mcp SDK removed Server.list_tools() and renamed ToolAnnotations to Annotations, causing uvx/npx MCP server failures
- Version skew fix: pin mcp<=1.6 (verified working: mcp==1.2.0 + mcp-server-git==0.5.0) in uvx invocation
- uvx cache pitfall: uvx --with 'mcp<1.7' can silently reuse cached venv and ignore the pin; force fresh resolution by pinning both packages explicitly
- Diagnostics include: pip show mcp | grep Version, hermes mcp test, curl http://localhost:8081/api/metrics, hermes mcp catalog, hermes logs --level WARNING --since 1h

## Concepts
- MCP troubleshooting
- SDK compatibility
- uvx MCP server pinning

_Importance: 5 · Confidence: 1_
