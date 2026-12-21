---
type: CommandRun
title: Inspected Hermes serve processes and default profile MCP server enabled states
description: Diagnostic terminal check of running serve processes and MCP config in /Users/davec/.hermes/profiles/default/config.yaml
resource: agentmemory://observation/obs_mtf9snjr_2d1b3e131464
tags: ["Hermes agent runtime", "MCP servers", "profile config.yaml", "process inspection with ps", "commandrun"]
timestamp: 2026-08-30T03:49:03.923214+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 4
confidence: 1
---
# Summary

A diagnostic shell command was run to identify which Hermes serve processes are actually running and to verify which MCP servers are enabled in the default profile. The results show three untagged serve processes and only two enabled MCP servers, which matters for determining whether MCP tools are being exposed to agents.

## Facts
- Three serve processes were found: PID 23443, PID 23722, and PID 57419; none carried a --profile flag and none had a HERMES_HOME environment variable set
- Default profile config is at /Users/davec/.hermes/profiles/default/config.yaml and contains an mcp_servers mapping
- Enabled MCP servers in default profile: agentmemory (True) and context7 (True)
- Disabled MCP servers in default profile: cloudflare, comfyui, desktop-commander, git, basic-memory, brave-search, apple-mcp, macos-community, browser-tools, iMCP, sequential-thinking, puppeteer, atlassian, redmine, docmost, zen, ollama-router, hugging_face, paypal, stripe, Homebrew, canva (all enabled=False)
- Command exited with code 0 and produced no error output

## Concepts
- Hermes agent runtime
- MCP servers
- profile config.yaml
- process inspection with ps

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 4 · Confidence: 1_
