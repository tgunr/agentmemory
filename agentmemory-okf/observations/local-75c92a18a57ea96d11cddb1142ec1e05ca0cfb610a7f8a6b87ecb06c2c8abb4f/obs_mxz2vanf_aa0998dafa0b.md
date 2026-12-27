---
type: CommandRun
title: MCP process memory inventory check
description: Ran ps/awk to list MCP-related processes and total RSS
resource: agentmemory://observation/obs_mxz2vanf_aa0998dafa0b
tags: ["process monitoring", "memory usage profiling", "MCP server processes", "RSS memory accounting", "commandrun"]
timestamp: 2026-12-22T19:09:22.731298+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

A diagnostic terminal command inventoried running MCP server processes (docmost-mcp, basic-memory, zen/redmine/ollama/sequential patterns) and summed their RSS. The snapshot shows 12 processes consuming 803 MB total, dominated by docmost-mcp and basic-memory, useful for tracking memory growth of the local MCP infrastructure.

## Facts
- Command ran at 13:09:22, exit code 0, duration 389ms
- Total memory: 803 MB across 12 MCP-related processes
- Three docmost-mcp node processes each use ~105-109 MB RSS under parent PID 2976847
- basic-memory python3 process (PID 3537089) uses 161908 KB (~158 MB)
- Multiple agentmemory standalone.mjs and npx processes use ~52-59 MB each
- Two socat listener processes on ports 9701 and 9703 use ~4-5 KB each
- Most MCP processes share parent PID 2976847; two socat processes have parent PID 10387

## Concepts
- process monitoring
- memory usage profiling
- MCP server processes
- RSS memory accounting

## Files
- `/opt/mcp/docmost-mcp/build/index.js`
- `/opt/mcp/agentmemory/dist/standalone.mjs`

_Importance: 5 · Confidence: 1_
