---
type: CommandRun
title: Inspected MCP server configs in ~/.hermes/config.yaml
description: grep for redmine/docmost/zen/ollama-router/cloudflare/agentmemory and lines 520-640
resource: agentmemory://observation/obs_mxz2lcll_74f318b6fb76
tags: ["MCP server configuration", "Model Context Protocol", "hermes config.yaml", "commandrun"]
timestamp: 2026-12-22T19:01:38.697208+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

A terminal command searched ~/.hermes/config.yaml for MCP server entries matching redmine, docmost, zen, ollama-router, cloudflare, and agentmemory, then displayed lines 520-640. The output reveals multiple MCP server configurations with commands, args, environment variables (some as secret placeholders), and lazy/enabled flags. ollama-router is explicitly enabled while several others are disabled or lazy.

## Facts
- agentmemory at line 464-465: command /opt/mcp/agentmemory/dist/standalone.mjs
- cloudflare at line 490+: url https://mcp.cloudflare.com/mcp?codemode=false, lazy: true
- docmost: command /usr/bin/node, args /opt/mcp/docmost-mcp/build/index.js, DOCMOST_API_URL http://pve.local:4000/api, DOCMOST_EMAIL davec@mac.com, DOCMOST_PASSWORD ${DOCMOST_PASSWORD}, lazy: true
- redmine: command npx, args -y @onozaty/redmine-mcp-server, REDMINE_API_KEY ${REDMINE_API_KEY}, REDMINE_URL http://pve.local:3000, lazy: true
- zen: command /opt/mcp/zen-mcp-server/.venv/bin/python, args /opt/mcp/zen-mcp-server/server.py, env includes GEMINI_API_KEY, OPENAI_API_KEY, OPENROUTER_API_KEY, XAI_API_KEY, LOG_LEVEL DEBUG, CONVERSATION_TIMEOUT_HOURS 3, MAX_CONVERSATION_TURNS 20
- ollama-router: command /opt/mcp/mcp-ollama-router/.venv/bin/python, args -m ollama_router.server, OLLAMA_HOST http://127.0.0.1:11434, PYTHONPATH /opt/mcp/mcp-ollama-router/src, HF_HUB_OFFLINE 1, enabled: true
- memory config: provider builtin, memory_enabled true, flush_min_turns 6, memory_char_limit 4096, nudge_interval 10
- Credentials appear as ${VARIABLE} placeholders (DOCMOST_PASSWORD, REDMINE_API_KEY, GEMINI_API_KEY, OPENAI_API_KEY, OPENROUTER_API_KEY, XAI_API_KEY)

## Concepts
- MCP server configuration
- Model Context Protocol
- hermes config.yaml

## Files
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
