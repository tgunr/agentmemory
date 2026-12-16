---
type: CommandRun
title: Inspect warp-oss login command usage
description: Running help command for warp-oss binary
resource: agentmemory://observation/obs_mxoskxtc_c01af7522e9e
tags: ["CLI arguments", "environment variables", "cargo run", "authentication", "commandrun"]
timestamp: 2026-12-15T14:23:41.616482+00:00
source: agentmemory
session_id: local-bf8e0f948c58ea7efb555fbfea9ac8eb0fdd2aa5c000a3205dbb89cb87d55591
importance: 3
confidence: 1
---
# Summary

The agent executed the warp-oss login help command to understand the CLI interface. This reveals the necessary arguments and environment variables required for authentication and output formatting.

## Facts
- Command: `cargo run --quiet --bin warp-oss -- login --help`
- Requires `--api-key <API_KEY>` for server authentication
- Supports `WARP_API_KEY` environment variable
- Supports `--output-format` with values: json, ndjson, pretty, text
- Default output format is `pretty`

## Concepts
- CLI arguments
- environment variables
- cargo run
- authentication

## Files
- `~/Work/OpenWarp`

_Importance: 3 · Confidence: 1_
