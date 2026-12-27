---
type: CommandRun
title: Viewed first 120 lines of tools/mcp/schema.py
description: Ran sed in ~/.hermes/hermes-agent to inspect MCP schema conversion module
resource: agentmemory://observation/obs_mxma5xot_d4af5f6cf56b
tags: ["MCP schema conversion", "JSON schema normalization", "prompt injection detection", "description scanning", "mcp__server__tool naming", "commandrun"]
timestamp: 2026-12-13T20:12:36.173922+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

The agent read the first 120 lines of tools/mcp/schema.py to understand the MCP schema conversion logic, which includes JSON schema normalization, description injection pattern scanning, and local ref rewriting for provider compatibility. This matters because it defines how MCP tools are sanitized and exposed to LLM providers, including security scanning of tool descriptions for injection attempts.

## Facts
- File inspected: ~/.hermes/hermes-agent/tools/mcp/schema.py
- Module purpose: MCP tool schema conversion and naming — JSON-schema normalisation for provider compatibility, mcp__server__tool naming, utility-tool schemas, include/exclude filters, description injection scanning
- Contains _MCP_INJECTION_PATTERNS list scanning tool descriptions for prompt override, identity override, task override, system prompt injection, role tag injection, concealment instructions, network commands, base64 decode, code execution, and dangerous imports
- Contains _scan_mcp_description() function that logs warnings on suspicious description content
- Contains _rewrite_local_refs() to promote legacy definitions to $defs (Moonshot rejects draft-07 form)
- Cache file: mcp_schema_cache.json; view policy keys include tools, trust, spend_limit, tool_costs, timeout, parallel

## Concepts
- MCP schema conversion
- JSON schema normalization
- prompt injection detection
- description scanning
- mcp__server__tool naming

## Files
- `tools/mcp/schema.py`

_Importance: 5 · Confidence: 1_
