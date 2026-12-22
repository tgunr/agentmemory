---
type: CommandRun
title: Apply classify script to disable MCP servers except context7
description: Hermes default profile config updated via apply_classify.py
resource: agentmemory://observation/obs_mtf3sli4_6af52b990563
tags: ["MCP server configuration", "Hermes profiles", "context7", "commandrun"]
timestamp: 2026-08-30T01:01:03.577093+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 6
confidence: 1
---
# Summary

Executed the Hermes classify apply script to enable only context7 and disable all other MCP servers in the default profile. The script wrote config.yaml flipping 22 flags, and a verification snippet confirmed context7 is the only explicitly enabled server while canva and desktop-commander remain unenabled. This matters because it reconfigures the MCP server set for the Hermes agent.

## Facts
- Ran apply_classify.py --enable context7 --apply with HERMES_HOME set to /Users/davec/.hermes/profiles/default
- 11 servers disabled: agentmemory, cloudflare, brave-search, apple-mcp, macos-community, browser-tools, iMCP, sequential-thinking, redmine, docmost, Homebrew
- 22 server flags flipped total in /Users/davec/.hermes/profiles/default/config.yaml
- After change, only context7 is explicitly enabled; canva present but not enabled; desktop-commander enabled is None
- Verification script exited 0, confirming context7 is the sole explicitly enabled server

## Concepts
- MCP server configuration
- Hermes profiles
- context7

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`

_Importance: 6 · Confidence: 1_
