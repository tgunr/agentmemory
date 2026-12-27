---
type: CommandRun
title: Hermes CLI tools help and MCP configuration inspection
description: Ran hermes tools --help and filtered top-level help for MCP/config keywords
resource: agentmemory://observation/obs_mxz26e6j_4fd81c8d2ac8
tags: ["CLI tool configuration", "MCP servers", "Hermes CLI", "commandrun"]
timestamp: 2026-12-22T18:50:00.907596+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

Inspected the Hermes CLI help to understand tool management and MCP server configuration. The tools subcommand supports enabling/disabling/listing toolsets and MCP tools, while the top-level CLI exposes mcp and tools subcommands for managing server connections and per-platform tool enablement.

## Facts
- Executed terminal command in ~/.hermes: hermes tools --help and hermes --help | grep -iE "mcp|tools|token|context"
- Exit code 0, no error, duration 4521 ms
- hermes tools subcommands: list, disable, enable, post-setup; option --summary prints enabled tools per platform
- MCP tools use server:tool notation (e.g. github:create_issue); built-in toolsets use plain names (e.g. web, memory)
- Top-level hermes help references subcommands: tools, mcp, approvals, debug, and options including --toolsets and --resume

## Concepts
- CLI tool configuration
- MCP servers
- Hermes CLI

## Files
- `~/.hermes`

_Importance: 5 · Confidence: 1_
