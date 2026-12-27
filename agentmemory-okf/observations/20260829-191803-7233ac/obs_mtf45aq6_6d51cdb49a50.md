---
type: discovery
title: MCP troubleshooting skill retrieved via skill_view
description: skill_view for mcp-troubleshooting returned the full troubleshooting guide
resource: agentmemory://observation/obs_mtf45aq6_6d51cdb49a50
tags: ["MCP SDK compatibility", "version skew", "uvx pinning", "mcp-troubleshooting", "discovery"]
timestamp: 2026-08-30T01:10:56.137641+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 4
confidence: 1
---
# Summary

The agent viewed the mcp-troubleshooting skill, which documents MCP connectivity and SDK compatibility failures. It covers two root causes: the deprecated HTTP client rejecting verify in SDK 1.12-1.23 (fixed by upgrading to 1.24+), and ToolAnnotations/Server.list_tools errors from version skew when uvx/npx pulls a newer mcp than the server expects (fixed by pinning mcp<=1.6 and explicitly pinning both packages to bypass the uvx cache).

## Facts
- Skill name: mcp-troubleshooting, version 1.0.0, author Hermes Agent, license MIT, platforms linux/macos/windows
- Tags: MCP, Troubleshooting, Debugging; related skill: mcp/native-mcp
- "verify" keyword argument error affects MCP SDK 1.12.x through 1.23.x; fix is upgrading to mcp>=1.24.0, or removing ssl_verify/client_cert for HTTP servers
- uvx/npx ToolAnnotations or Server.list_tools AttributeError/ImportError indicates version skew, not a config bug; pin mcp<=1.6 (verified mcp==1.2.0 + mcp-server-git==0.5.0)
- uvx --with can silently reuse a cached venv and ignore pins; force fresh resolution by explicitly pinning both mcp and the server package

## Concepts
- MCP SDK compatibility
- version skew
- uvx pinning
- mcp-troubleshooting

_Importance: 4 · Confidence: 1_
