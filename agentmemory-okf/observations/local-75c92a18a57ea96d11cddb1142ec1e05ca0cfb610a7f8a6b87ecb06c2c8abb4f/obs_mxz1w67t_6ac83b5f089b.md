---
type: CommandRun
title: Inspect Hermes config model and MCP servers
description: Python heredoc read ~/.hermes/profiles/default/config.yaml and printed model + MCP server settings
resource: agentmemory://observation/obs_mxz1w67t_6ac83b5f089b
tags: ["MCP servers", "Hermes configuration", "model provider config", "terminal command execution", "commandrun"]
timestamp: 2026-12-22T18:42:04.025057+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

A terminal command ran a Python heredoc to dump selected keys from the Hermes default profile config, revealing the kilocode model provider and the full list of MCP servers with their enabled status and commands/URLs. Only three MCP servers are currently enabled: agentmemory, basic-memory, and docmost. The command succeeded and was auto-approved under a pre-existing always-approval rule for script execution.

## Facts
- Config file: ~/.hermes/profiles/default/config.yaml
- Model: kilo-auto/free by kilocode, base_url https://api.kilo.ai/api/gateway, context_length 256000
- Enabled MCP servers: agentmemory (/opt/mcp/agentmemory/dist/standalone.mjs), basic-memory (/Users/davec/.local/bin/basic-memory), docmost (/usr/bin/node)
- Disabled MCP servers include cloudflare, comfyui, desktop-commander, git, context7, brave-search, apple-mcp, macos-community, browser-tools, iMCP, sequential-thinking, puppeteer, atlassian, redmine, zen, ollama-router, hugging_face, paypal, stripe, Homebrew, canva
- Command was flagged for heredoc script execution and auto-approved via a saved 'always' approval; exit_code 0, status ok
- task_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f

## Concepts
- MCP servers
- Hermes configuration
- model provider config
- terminal command execution

## Files
- `~/.hermes/profiles/default/config.yaml`

_Importance: 5 · Confidence: 1_
