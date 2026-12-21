---
type: CommandRun
title: Checked Hermes configs for literal API keys and MCP references
description: Read-only inspection of global and profile YAML configs
resource: agentmemory://observation/obs_mtbfdegg_0c14e4dc7fb8
tags: ["YAML configuration", "MCP server", "API key reference", "credential redaction", "environment variables", "Hermes profiles", "commandrun"]
timestamp: 2026-08-27T11:14:05.217406+00:00
source: agentmemory
session_id: 20260827_054258_2196fc
importance: 5
confidence: 1
---
# Summary

A terminal command inspected Hermes configuration files to determine whether API credentials were stored as literal values or references. The global kilocode key and Cloudflare Authorization header appear populated/literal with values redacted, while Brave-search has an env entry but its value is redacted. This matters if plaintext credentials are being replaced with references.

## Facts
- Global config /Users/davec/.hermes/config.yaml lines 97-99 define a kilocode provider with API endpoint https://api.kilo.ai/api/gateway and an api_key value that appears populated/literal; the credential is redacted.
- The same global config lists model routes including kilocode/kilo-auto/free and openrouter/tencent/hy3:free.
- Default profile /Users/davec/.hermes/profiles/default/config.yaml enables brave-search via npx with args -y and @modelcontextprotocol/server-brave-search; its env block contains an API-key entry whose value is redacted.
- Profile /Users/davec/.hermes/profiles/cc/config.yaml configures cloudflare MCP URL https://mcp.cloudflare.com/mcp with an Authorization Bearer header that appears literal/not templated and is redacted; cloudflare is disabled with enabled: false.

## Concepts
- YAML configuration
- MCP server
- API key reference
- credential redaction
- environment variables
- Hermes profiles

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/Users/davec/.hermes/profiles/cc/config.yaml`

_Importance: 5 · Confidence: 1_
