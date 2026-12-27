---
type: CommandRun
title: MCP server status and OAuth auth failures
description: Checked hermes mcp list and gateway logs for MCP authentication issues
resource: agentmemory://observation/obs_mxz2d5eb_e61b89ecc2e3
tags: ["MCP OAuth", "non-interactive authentication", "hermes mcp login", "gateway logs", "MCP server parking", "commandrun"]
timestamp: 2026-12-22T18:55:16.115723+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 6
confidence: 1
---
# Summary

The command inspected MCP server registration/status and gateway logs, revealing several OAuth-dependent MCP servers parked due missing interactive authorization. This matters because those MCP tools are unavailable until each server is authenticated interactively and the gateway is restarted or reloaded.

## Facts
- The terminal command ran from ~/.hermes with timeout 60, listing MCP servers and grepping logs/agent.log for MCP registration, connection, failure, or error lines.
- hermes mcp list showed zen enabled at /opt/mcp/zen-mcp-server and ollama-router enabled at /opt/mcp/mcp-ollama-route...; NextCloud disabled at https://cloud.polymicro.n... and BTT disabled at http://127.0.0.1:64832/mcp.
- Gateway log at 2026-12-22 12:47:51 showed token refresh failed with 400 and an OAuth flow error.
- canva failed initial authentication and was parked from connecting to parked with OAuthNonInteractiveError because browser authorization is required in a non-interactive/background session.
- paypal, stripe, and robinhood failed initial authentication because the environment was non-interactive and no cached tokens were found under /home/davec/.hermes/mcp-tokens/paypal.json, /home/davec/.hermes/mcp-tokens/stripe.json, and /home/davec/.hermes/mcp-tokens/robinhood.json.
- The log advises running hermes mcp login interactively for the affected server, then restarting or reloading the gateway.

## Concepts
- MCP OAuth
- non-interactive authentication
- hermes mcp login
- gateway logs
- MCP server parking

## Files
- `/home/davec/.hermes/mcp-tokens/paypal.json`
- `/home/davec/.hermes/mcp-tokens/stripe.json`
- `/home/davec/.hermes/mcp-tokens/robinhood.json`

_Importance: 6 · Confidence: 1_
