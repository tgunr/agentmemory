---
type: CommandRun
title: Inspected Hermes config for dashboard, auth, and MCP settings
description: Grep of ~/.hermes/config.yaml returned dashboard, delegation, and MCP server sections.
resource: agentmemory://observation/obs_mxyfe02y_f5b4e34b0e6a
tags: ["Hermes config YAML", "MCP server configuration", "OAuth authentication", "dashboard basic auth", "delegation settings", "commandrun"]
timestamp: 2026-12-22T08:12:04.714888+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 4
confidence: 1
---
# Summary

A terminal grep inspected the local Hermes configuration for dashboard auth, delegation, and MCP server settings. The output shows the dashboard and delegation values plus which MCP integrations are enabled or disabled, with sensitive credential fields redacted or omitted.

## Facts
- The command searched ~/.hermes/config.yaml for dashboard, auth, and webapp and returned matching sections around lines 209-228 and 487-588.
- The dashboard section has basic_auth with username admin and session_ttl_seconds 0; password and credential fields are present but omitted as sensitive.
- Dashboard settings include public_url empty, show_token_analytics false, theme midnight, and oauth client_id and portal_url empty.
- Delegation settings have api_key, api_mode, and base_url empty; child_timeout_seconds is 600, inherit_mcp_toolsets is true, and max_concurrent_children is 10.
- The Cloudflare MCP server is enabled with OAuth auth and includes many excluded tool patterns for account and security related tools.
- Several MCP servers such as Canva, Hugging Face, iMCP, PayPal, and Puppeteer are configured with OAuth and disabled in the shown excerpt.
- The zen MCP server runs via /opt/mcp/zen-mcp-server/.venv/bin/python with server.py and sets COMPOSE_PROJECT_NAME zen-mcp, CONVERSATION_TIMEOUT_HOURS 3, DEFAULT_MODEL auto, DEFAULT_THINKING_MODE_THINKDEEP high, and GEMINI_API_KEY from the environment.

## Concepts
- Hermes config YAML
- MCP server configuration
- OAuth authentication
- dashboard basic auth
- delegation settings

## Files
- `~/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
