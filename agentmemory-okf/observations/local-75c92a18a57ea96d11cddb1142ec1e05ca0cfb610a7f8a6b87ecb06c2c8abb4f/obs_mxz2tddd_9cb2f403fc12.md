---
type: CommandRun
title: Compared MCP server configs across Hermes profiles
description: Ran terminal command to list enabled MCP servers in root, default, systems, ctc, and free profiles
resource: agentmemory://observation/obs_mxz2tddd_9cb2f403fc12
tags: ["MCP servers", "configuration profiles", "YAML config comparison", "commandrun"]
timestamp: 2026-12-22T19:07:52.945233+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

Executed a terminal command to compare enabled MCP servers between the root Hermes config.yaml and four profile configs (default, systems, ctc, free). The output reveals significant variation in MCP server enablement across profiles, with the systems profile having the most servers enabled and root having the fewest. This appears to be a configuration audit or discovery step for understanding which MCP servers are active in each Hermes profile context.

## Facts
- Command ran in ~/.hermes with duration 3517ms and exit code 0
- Root config.yaml enabled MCP servers: agentmemory, cloudflare, docmost
- default profile enabled MCP servers: agentmemory, basic-memory, docmost
- systems profile enabled MCP servers: agentmemory, desktop-commander, basic-memory, context7, brave-search, apple-mcp, sequential-thinking, redmine, docmost, Homebrew, cloudflare, cloud, freename
- ctc profile enabled MCP servers: agentmemory, apple-mcp, cloudflare, comfyui, docmost, iMCP, redmine, BTT
- free profile enabled MCP servers: agentmemory, apple-mcp, comfyui, docmost, iMCP, redmine, BTT
- Command was auto-approved via an 'always' approval rule saved earlier

## Concepts
- MCP servers
- configuration profiles
- YAML config comparison

## Files
- `/home/davec/.hermes/config.yaml`
- `/home/davec/.hermes/profiles/default/config.yaml`
- `/home/davec/.hermes/profiles/systems/config.yaml`
- `/home/davec/.hermes/profiles/ctc/config.yaml`
- `/home/davec/.hermes/profiles/free/config.yaml`

_Importance: 5 · Confidence: 1_
