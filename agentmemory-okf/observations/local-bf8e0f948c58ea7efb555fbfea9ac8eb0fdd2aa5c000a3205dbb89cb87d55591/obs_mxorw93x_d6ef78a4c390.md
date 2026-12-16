---
type: CommandRun
title: Discover WarpOss CLI commands
description: Running --help on the WarpOss executable
resource: agentmemory://observation/obs_mxorw93x_d6ef78a4c390
tags: ["CLI argument parsing", "subcommands", "JSON output format", "MCP servers", "commandrun"]
timestamp: 2026-12-15T14:04:29.853390+00:00
source: agentmemory
session_id: local-bf8e0f948c58ea7efb555fbfea9ac8eb0fdd2aa5c000a3205dbb89cb87d55591
importance: 3
confidence: 1
---
# Summary

The user executed the WarpOss binary with the --help flag to understand its command-line interface. This reveals the primary subcommands for interacting with Oz, managing environments, MCP servers, and cloud runners.

## Facts
- The binary is located at ~/Work/OpenWarp/target/debug/bundle/osx/WarpOss.app/Contents/MacOS/warp-oss
- Core subcommands include: agent, environment, mcp, run, model, memory, login, integration, schedule, secret, and artifact
- Supported output formats: json, ndjson, pretty, and text
- Authentication can be provided via --api-key or the WARP_API_KEY environment variable

## Concepts
- CLI argument parsing
- subcommands
- JSON output format
- MCP servers

## Files
- `~/Work/OpenWarp/target/debug/bundle/osx/WarpOss.app/Contents/MacOS/warp-oss`

_Importance: 3 · Confidence: 1_
