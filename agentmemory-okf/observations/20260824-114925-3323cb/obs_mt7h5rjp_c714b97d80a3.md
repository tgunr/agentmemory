---
type: discovery
title: MCP troubleshooting skill retrieved
description: Viewed mcp-troubleshooting skill (v1.0.0) by Hermes Agent
resource: agentmemory://observation/obs_mt7h5rjp_c714b97d80a3
tags: ["MCP troubleshooting", "SDK version compatibility", "version skew", "uvx cache pitfall", "Model Context Protocol", "discovery"]
timestamp: 2026-08-24T16:53:03.468753+00:00
source: agentmemory
session_id: 20260824_114925_3323cb
importance: 5
confidence: 1
---
# Summary

Retrieved the mcp-troubleshooting skill documenting MCP connectivity failures and SDK compatibility issues. Key findings include the 'verify' keyword argument error fixed by upgrading to MCP SDK 1.24.0+, and a version skew where newer mcp SDKs removed Server.list_tools() and renamed ToolAnnotations, requiring pinning mcp<=1.6 with explicit package pins to avoid uvx cache reuse.

## Facts
- Skill: mcp-troubleshooting, version 1.0.0, author: Hermes Agent, license: MIT, platforms: linux/macos/windows
- Tags: MCP, Troubleshooting, Debugging; related skill: mcp/native-mcp
- MCP SDK 1.12.x-1.23.x deprecated HTTP client rejects 'verify' kwarg; fix: pip install 'mcp>=1.24.0'
- Newer mcp SDK removed Server.list_tools() and renamed ToolAnnotations to Annotations, causing version skew with older mcp-server-* packages
- Fix for uvx/npx skew: pin mcp<=1.6 (verified mcp==1.2.0 + mcp-server-git==0.5.0), pin both packages explicitly to bypass uvx cache reuse
- Diagnostics: pip show mcp, hermes mcp test, hermes mcp catalog, hermes logs --level WARNING --since 1h

## Concepts
- MCP troubleshooting
- SDK version compatibility
- version skew
- uvx cache pitfall
- Model Context Protocol

_Importance: 5 · Confidence: 1_
