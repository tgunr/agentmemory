---
type: CommandRun
title: Counted MCP servers and skills per Hermes profile
description: Ran Python YAML parsing in ~/.hermes across 7 agent profiles
resource: agentmemory://observation/obs_muqo03aq_f485c7c505e2
tags: ["MCP server configuration", "Hermes agent profiles", "YAML config parsing", "commandrun"]
timestamp: 2026-10-02T07:51:55.824824+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 5
confidence: 1
---
# Summary

A terminal command inspected Hermes agent profiles in ~/.hermes, counting configured MCP servers and skills directories. Most profiles (ai, cc, default, ollama) have 24 MCP servers; designer and systems have 25; worker has none. Skills directories vary widely: cc has 40, worker has 12, default has 2, revealing configuration drift across profiles, especially worker lacking MCP servers entirely.

## Facts
- ai: 24 mcp_servers (first 6: Homebrew, agentmemory, apple-mcp, atlassian, basic-memory, brave-search)
- cc: 24 mcp_servers
- default: 24 mcp_servers
- designer: 25 mcp_servers
- ollama: 24 mcp_servers
- systems: 25 mcp_servers
- worker: 0 mcp_servers
- worker skills dir: 12 items
- cc skills dir: 40 items
- default skills dir: 2 items
- Command used ~/.hermes/hermes-agent/.venv/bin/python3 to parse profiles/*/config.yaml

## Concepts
- MCP server configuration
- Hermes agent profiles
- YAML config parsing

## Files
- `~/.hermes/profiles/ai/config.yaml`
- `~/.hermes/profiles/cc/config.yaml`
- `~/.hermes/profiles/default/config.yaml`
- `~/.hermes/profiles/designer/config.yaml`
- `~/.hermes/profiles/ollama/config.yaml`
- `~/.hermes/profiles/systems/config.yaml`
- `~/.hermes/profiles/worker/config.yaml`

_Importance: 5 · Confidence: 1_
