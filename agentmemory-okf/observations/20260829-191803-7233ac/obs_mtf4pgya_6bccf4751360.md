---
type: Observation
title: Viewed mcp-troubleshooting skill
description: skill_view tool retrieved MCP connectivity troubleshooting reference
resource: agentmemory://observation/obs_mtf4pgya_6bccf4751360
tags: ["MCP troubleshooting", "MCP SDK version compatibility", "uvx/npx version skew", "observation"]
timestamp: 2026-08-30T01:26:37.325273+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 4
confidence: 1
---
# Summary

Viewed the mcp-troubleshooting skill, a quick-reference guide for MCP server connection failures and SDK compatibility issues. It documents the 'verify' keyword argument error on MCP SDK 1.12.x-1.23.x (fixed by upgrading to 1.24.0+) and uvx/npx version skew causing AttributeError/ImportError on list_tools/ToolAnnotations (fixed by pinning mcp<=1.6).

## Facts
- Skill name: mcp-troubleshooting; description: MCP connectivity troubleshooting, SDK compatibility fixes, and error diagnosis
- Tags: MCP, Troubleshooting, Debugging; related skill: mcp/native-mcp; author: Hermes Agent; version 1.0.0; license MIT; platforms linux/macos/windows
- HTTP transport error: streamablehttp_client() got unexpected keyword argument 'verify' on MCP SDK 1.12.x-1.23.x; fix: pip install 'mcp>=1.24.0'
- uvx/npx MCP servers fail with AttributeError 'Server' has no attribute 'list_tools' or ImportError cannot import 'ToolAnnotations' from 'mcp.types'
- Version skew root cause: newer mcp SDK removed Server.list_tools() and renamed ToolAnnotations to Annotations; fix: pin mcp<=1.6 (verified mcp==1.2.0 + mcp-server-git==0.5.0) in uvx invocation
- Diagnostics include pip show mcp, hermes mcp test, hermes mcp catalog, hermes logs commands, and curl http://localhost:8081/api/metrics

## Concepts
- MCP troubleshooting
- MCP SDK version compatibility
- uvx/npx version skew

## Files
- `mcp-troubleshooting skill`

_Importance: 4 · Confidence: 1_
