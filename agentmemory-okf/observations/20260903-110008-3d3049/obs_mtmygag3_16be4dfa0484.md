---
type: CommandRun
title: MCP run_javascript reveals get_trigger_json returns object not string
description: Local MCP server at 127.0.0.1:64832, session 8372295C-0BBD-4C82-8381-A49E9DACC0BA
resource: agentmemory://observation/obs_mtmygag3_16be4dfa0484
tags: ["MCP JSON-RPC", "run_javascript tool", "ai.get_trigger_json", "JavaScript object vs JSON string parsing", "commandrun"]
timestamp: 2026-09-04T12:53:40.704343+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

Investigated the return type of ai.get_trigger_json via the MCP run_javascript tool on a local server. The first call confirmed the function returns a JavaScript object, and the second call demonstrated that attempting to JSON.parse the already-parsed object throws a SyntaxError, meaning downstream code should not re-parse the result.

## Facts
- Two curl POST requests to http://127.0.0.1:64832/mcp using Mcp-Session-Id header and JSON-RPC 2.0
- First call (id 204): ai.get_trigger_json({uuid:"8D84F1AD-D8A5-4EF8-88B6-6A5F968245E5"}) returned typeof "object"
- Second call (id 205): JSON.parse(all) failed with SyntaxError: Unexpected identifier "object" because the result was already a parsed object, not a JSON string
- Both calls used the run_javascript MCP tool to execute inline async JavaScript against the ai namespace

## Concepts
- MCP JSON-RPC
- run_javascript tool
- ai.get_trigger_json
- JavaScript object vs JSON string parsing

_Importance: 5 · Confidence: 1_
