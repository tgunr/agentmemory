---
type: CommandRun
title: Searched agentmemory CLI for viewer/rest host env vars
description: Only AGENTMEMORY_REST_HOST exists; no AGENTMEMORY_VIEWER_HOST found
resource: agentmemory://observation/obs_mxu67sl1_a48a142a5a61
tags: ["agentmemory CLI", "environment variables", "host binding", "commandrun"]
timestamp: 2026-12-19T08:44:13.813852+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 4
confidence: 1
---
# Summary

The grep confirmed the agentmemory CLI only honors AGENTMEMORY_REST_HOST (defaulting to loopback 127.0.0.1) and has no AGENTMEMORY_VIEWER_HOST variable. This explains viewer host binding cannot be controlled via that env var.

## Facts
- Command grepped /opt/mcp/agentmemory/dist/cli.mjs for AGENTMEMORY_VIEWER_HOST and AGENTMEMORY_REST_HOST
- AGENTMEMORY_VIEWER_HOST produced no matches
- AGENTMEMORY_REST_HOST defaults to 127.0.0.1 (process.env.AGENTMEMORY_REST_HOST || "127.0.0.1")
- REST host is interpolated into config_override YAML as host field

## Concepts
- agentmemory CLI
- environment variables
- host binding

## Files
- `/opt/mcp/agentmemory/dist/cli.mjs`

_Importance: 4 · Confidence: 1_
