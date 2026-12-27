---
type: CommandRun
title: MCP server transport tests via hermes CLI
description: Testing 6 MCP servers (agentmemory, cloudflare, docmost, redmine, zen, ollama-router)
resource: agentmemory://observation/obs_mxz299wo_8f636f2418fc
tags: ["MCP server testing", "hermes CLI", "stdio transport", "HTTP transport", "commandrun"]
timestamp: 2026-12-22T18:52:15.336838+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

Ran hermes mcp test against six MCP servers to verify transport configuration and connectivity. All tests passed without errors, confirming stdio transports for five servers and HTTP transport for cloudflare. Output was captured to /tmp/mcptest-*.txt files for each server.

## Facts
- Command executed from ~/.hermes using `hermes mcp test` for each server with 40s timeout
- agentmemory: stdio → /opt/mcp/agentmemory/dist/standalone.mjs
- cloudflare: HTTP → https://mcp.cloudflare.com/mcp?codemode=false
- docmost: stdio → /usr/bin/node
- redmine: stdio → npx
- zen: stdio → /opt/mcp/zen-mcp-server/.venv/bin/python
- ollama-router: stdio → /opt/mcp/mcp-ollama-router/.venv/bin/python
- All 6 tests completed successfully (exit_code 0, is_error false), each producing 4 lines of output
- Duration: 51666ms (~51.7 seconds)

## Concepts
- MCP server testing
- hermes CLI
- stdio transport
- HTTP transport

## Files
- `/tmp/mcptest-agentmemory.txt`
- `/tmp/mcptest-cloudflare.txt`
- `/tmp/mcptest-docmost.txt`
- `/tmp/mcptest-redmine.txt`
- `/tmp/mcptest-zen.txt`
- `/tmp/mcptest-ollama-router.txt`

_Importance: 5 · Confidence: 1_
