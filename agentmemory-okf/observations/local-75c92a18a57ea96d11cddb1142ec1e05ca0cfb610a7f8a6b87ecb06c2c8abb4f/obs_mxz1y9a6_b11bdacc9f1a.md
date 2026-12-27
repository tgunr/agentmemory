---
type: CommandRun
title: MCP tool name frequency scan in ~/.hermes
description: Ran grep pipeline to count mcp__ tool references and list files containing them
resource: agentmemory://observation/obs_mxz1y9a6_b11bdacc9f1a
tags: ["MCP (Model Context Protocol) tool names", "grep frequency analysis", "Cloudflare Zero Trust API resources", "シェルパイプライン", "commandrun"]
timestamp: 2026-12-22T18:43:41.310955+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

A terminal command was executed to analyze MCP tool usage patterns by counting mcp__-prefixed tool names in log files and listing all files containing mcp__ references. The scan revealed 20 Cloudflare Zero Trust MCP tools each appearing 34 times, along with numerous cache and session files that reference MCP tool names, suggesting heavy MCP tool usage in this Hermes environment.

## Facts
- Command ran in ~/.hermes with duration 59560ms, status ok, no error
- Found 20 mcp__ tool names each occurring exactly 34 times in logs/errors.log
- Tool names are all Cloudflare Zero Trust MCP resources (e.g., mcp__cloudflare__zeroTrust_riskScoring_integrations_references_get)
- Files containing mcp__ include cache/pruned JSON skill/tool search files, cache/mcp_schema_cache.json, cache/plugin-catalog.json, terminal output logs, googleapiclient discovery cache, and webui session JSON/JSONL files

## Concepts
- MCP (Model Context Protocol) tool names
- grep frequency analysis
- Cloudflare Zero Trust API resources
- シェルパイプライン

## Files
- `~/.hermes/logs/errors.log`
- `~/.hermes/cache/mcp_schema_cache.json`
- `~/.hermes/cache/plugin-catalog.json`
- `~/.hermes/webui/sessions`

_Importance: 5 · Confidence: 1_
