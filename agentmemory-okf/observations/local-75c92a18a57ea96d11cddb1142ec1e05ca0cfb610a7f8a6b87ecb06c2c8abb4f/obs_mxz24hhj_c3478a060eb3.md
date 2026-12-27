---
type: CommandRun
title: Inspected MCP schema cache and cron references
description: Ran Python summary over ~/.hermes/cache/mcp_schema_cache.json and grepped hooks/cron for service refs
resource: agentmemory://observation/obs_mxz24hhj_c3478a060eb3
tags: ["MCP schema cache", "MCP server tools inventory", "cron job service references", "commandrun"]
timestamp: 2026-12-22T18:48:31.879495+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 4
confidence: 1
---
# Summary

A terminal command summarized the MCP schema cache in ~/.hermes/cache/mcp_schema_cache.json, listing tool counts, write timestamps, and fingerprints for twelve MCP servers, then searched hooks/ and cron/jobs.json for references to several services, finding a match in cron/jobs.json. This is a read-only inspection of cache state and scheduled job references.

## Facts
- Command ran in ~/.hermes, duration 691ms, exit code 0, no error
- MCP cache entries: agentmemory=54 tools, cloudflare=3082 tools, redmine=90 tools, zen=18 tools, flow=14 tools, desktop-commander=13 tools, docmost=11 tools, macos-community=2 tools, ollama-router=2 tools, context7=2 tools, deepwiki=3 tools, sequential-thinking=1 tool
- Each cache entry includes written_at timestamp and fingerprint prefix
- Grep for agentmemory|cloudflare|docmost|redmine|zen|ollama-router in hooks/ and cron/jobs.json matched cron/jobs.json
- Command was flagged for heredoc script execution and auto-approved via saved 'always' approval

## Concepts
- MCP schema cache
- MCP server tools inventory
- cron job service references

## Files
- `~/.hermes/cache/mcp_schema_cache.json`
- `cron/jobs.json`
- `hooks/`

_Importance: 4 · Confidence: 1_
