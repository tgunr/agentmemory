---
type: CommandRun
title: Verified reload.mcp handler registration in tui_gateway.server
description: Python introspection of server._methods via execute_code
resource: agentmemory://observation/obs_mtf3itpb_1cf65c4c5b1a
tags: ["MCP server management", "method registry introspection", "tui_gateway.server", "reload.mcp handler", "commandrun"]
timestamp: 2026-08-30T00:53:27.644541+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 5
confidence: 1
---
# Summary

Ran Python code to introspect tui_gateway.server and confirm that the 'reload.mcp' handler is registered before attempting to invoke it. The handler exists with signature (rid, params), and several related MCP and reload methods are available on the server object. This validates that the MCP reload endpoint can be called through the server's method dispatch.

## Facts
- handler 'reload.mcp' is registered in tui_gateway.server._methods
- handler signature is (rid, params)
- reload/mcp related methods: billing.auto_reload, mcp.setup.respond, reload.mcp, reload.env, skills.reload
- MCP server management methods registered: mcp.catalog, mcp.servers.list/add/set_api_key/test/remove/oauth.start/oauth.poll
- code executed from /Users/davec/.hermes/hermes-agent path inserted into sys.path
- execution completed successfully with exit_code 0 and 313 bytes of stdout

## Concepts
- MCP server management
- method registry introspection
- tui_gateway.server
- reload.mcp handler

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 5 · Confidence: 1_
