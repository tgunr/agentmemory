---
type: CommandRun
title: Hermes agent processes and TCP listeners inspected
description: macOS development environment process inventory via lsof and ps
resource: agentmemory://observation/obs_mxvul3yz_b434bff66c95
tags: ["process inspection", "TCP listener enumeration", "Hermes agent", "Python daemon", "node MCP", "commandrun"]
timestamp: 2026-12-20T12:54:12.057476+00:00
source: agentmemory
session_id: local-37d5aff47d19ec008369397d3dff8f43141ca070fd72afddd6e244789bc8676e
importance: 4
confidence: 1
---
# Summary

A terminal command inventoried running Hermes agent processes and TCP listeners to understand active services in the local environment. It revealed multiple Python services on ports 9101, 5001, 8787, 9120, and 22222, plus node-based comfyui-mcp processes and Hermes desktop components running on macOS arm64.

## Facts
- lsof shows node (PID 15880) listening on 127.0.0.1:3113
- python3.1 listening on 127.0.0.1:9101, 127.0.0.1:5001, *:8787, *:9120
- Python (PID 21467) listening on 127.0.0.1:22222
- Hermes desktop app running from /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app
- Python 3.14.9 located at /Users/davec/.hermes/tools/python-3.14.9+20261021-darwin-arm64/bin/python3
- Multiple node processes running /Users/davec/.hermes/node/bin/comfyui-mcp
- Active modules include hermes_cli.plugin_host_child, browser_harness.daemon, and hermes_cli process_supervisor.sh

## Concepts
- process inspection
- TCP listener enumeration
- Hermes agent
- Python daemon
- node MCP

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app`
- `/Users/davec/.hermes/tools/python-3.14.9+20261021-darwin-arm64/bin/python3`
- `/Users/davec/.hermes/node/bin/comfyui-mcp`

_Importance: 4 · Confidence: 1_
