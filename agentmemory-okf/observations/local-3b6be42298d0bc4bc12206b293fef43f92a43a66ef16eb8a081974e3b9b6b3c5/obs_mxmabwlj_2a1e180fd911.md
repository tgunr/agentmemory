---
type: CommandRun
title: MCP schema cache status across Hermes homes
description: Diagnosed lazy MCP server schema cache hits, misses, and TTL expiry in root and six profiles.
resource: agentmemory://observation/obs_mxmabwlj_2a1e180fd911
tags: ["MCP schema cache", "config fingerprint", "lazy MCP servers", "TTL expiry", "Hermes profiles", "ruamel.yaml", "commandrun"]
timestamp: 2026-12-13T20:17:14.695830+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 4
confidence: 1
---
# Summary

A diagnostic script checked lazy enabled MCP servers in the root Hermes home and six profiles by comparing config fingerprints and cache TTLs against /Users/davec/.hermes/cache/mcp_schema_cache.json. All runs succeeded, but many schema entries were expired, with worker also having two cache misses for atlassian and ollama-router.

## Facts
- Diagnostic command ran with /Users/davec/.hermes/hermes-agent/.venv/bin/python and used ruamel.yaml plus tools.mcp.schema.config_fingerprint.
- Homes checked: /Users/davec/.hermes and profiles ai, cc, designer, ollama, systems, worker; each config.yaml and cache/mcp_schema_cache.json was read if present.
- Root result: lazy-hit=1, cache-miss=-, expired=agentmemory, apple-mcp, comfyui, docmost, iMCP, redmine, BTT.
- profiles/ai result: lazy-hit=1, cache-miss=-, expired=agentmemory.
- profiles/cc result: lazy-hit=2, cache-miss=-, expired=agentmemory, desktop-commander, git, basic-memory, brave-search, apple-mcp, macos-community, browser-tools, iMCP, sequential-thinking, puppeteer, atlassian, redmine, docmost, zen, Homebrew.
- profiles/designer result: lazy-hit=1, cache-miss=-, expired=agentmemory, desktop-commander, git, brave-search, apple-mcp, macos-community, browser-tools, iMCP, sequential-thinking, redmine, docmost, cloudflare, Homebrew.
- profiles/ollama result: lazy-hit=1, cache-miss=-, expired=agentmemory, desktop-commander, git, brave-search, apple-mcp, macos-community, browser-tools, iMCP, sequential-thinking, redmine, docmost, Homebrew, canva.
- profiles/systems result: lazy-hit=1, cache-miss=-, expired=agentmemory, desktop-commander, basic-memory, brave-search, apple-mcp, sequential-thinking, redmine, docmost, Homebrew, cloudflare, cloud, freename.
- profiles/worker result: lazy-hit=1, cache-miss=['atlassian', 'ollama-router'], expired=agentmemory, desktop-commander, git, basic-memory, brave-search, apple-mcp, macos-community, browser-tools, iMCP, sequential-thinking, puppeteer, redmine, docmost, zen, Homebrew.
- Command exited 0; it was flagged as heredoc script execution and auto-approved by a saved 'always' approval.

## Concepts
- MCP schema cache
- config fingerprint
- lazy MCP servers
- TTL expiry
- Hermes profiles
- ruamel.yaml

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/cache/mcp_schema_cache.json`
- `/Users/davec/.hermes/profiles/ai/config.yaml`
- `/Users/davec/.hermes/profiles/ai/cache/mcp_schema_cache.json`
- `/Users/davec/.hermes/profiles/cc/config.yaml`
- `/Users/davec/.hermes/profiles/cc/cache/mcp_schema_cache.json`
- `/Users/davec/.hermes/profiles/designer/config.yaml`
- `/Users/davec/.hermes/profiles/designer/cache/mcp_schema_cache.json`
- `/Users/davec/.hermes/profiles/ollama/config.yaml`
- `/Users/davec/.hermes/profiles/ollama/cache/mcp_schema_cache.json`
- `/Users/davec/.hermes/profiles/systems/config.yaml`
- `/Users/davec/.hermes/profiles/systems/cache/mcp_schema_cache.json`
- `/Users/davec/.hermes/profiles/worker/config.yaml`
- `/Users/davec/.hermes/profiles/worker/cache/mcp_schema_cache.json`

_Importance: 4 · Confidence: 1_
