---
type: CommandRun
title: Inspect MCP server configs across Hermes profiles
description: Reads 7 config.yaml files and lists each mcp_servers entry with kind/enabled/lazy flags
resource: agentmemory://observation/obs_mxma9qk2_d5fd94e820b2
tags: ["MCP servers", "Hermes profiles", "YAML config audit", "commandrun"]
timestamp: 2026-12-13T20:15:33.554962+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 3
confidence: 1
---
# Summary

Audit script ran across 7 Hermes profile config files to enumerate MCP server definitions. It reports per-server transport type (stdio/http), enabled flag, and lazy flag. Main profile enables 8 of 19 servers; the ai profile enables only 2 of 24. Full output was truncated mid-listing.

## Facts
- Main config.yaml (~/.hermes/config.yaml) has 19 MCP servers: 8 enabled (agentmemory, apple-mcp, cloudflare, comfyui, docmost, iMCP, redmine, BTT), rest disabled
- profiles/ai/config.yaml has 24 MCP servers, mostly disabled (only agentmemory and context7 enabled)
- Output was truncated before showing remaining profiles (cc, designer, ollama, systems, worker)
- Script parses YAML with yaml.safe_load and classifies servers as stdio (command present) or http (url present)

## Concepts
- MCP servers
- Hermes profiles
- YAML config audit

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/ai/config.yaml`

_Importance: 3 · Confidence: 1_
