---
type: discovery
title: Inspected agentmemory-mcp binary for secrets and variable expansions
description: Post-tool-call hook output from terminal command on user device
resource: agentmemory://observation/obs_mxuc9xwh_51ca477cbc32
tags: ["MCP server binary inspection", "shell parameter expansion", "environment variable secrets", "discovery"]
timestamp: 2026-12-19T11:33:51.713301+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 4
confidence: 1
---
# Summary

A terminal command inspected the agentmemory-mcp MCP server binary to check for embedded secrets (AGENTMEMORY_SECRET) and shell variable expansion patterns. The binary path was resolved via readlink, and all searches returned empty or zero, indicating no hardcoded secrets or default-value parameter expansions are present in the file.

## Facts
- agentmemory-mcp symlink resolves to /opt/homebrew/lib/node_modules/@agentmemory/mcp/bin.mjs
- No occurrence of AGENTMEMORY_SECRET found in the binary
- Count of ${ patterns in the binary: 0
- No ${VAR:-default} shell parameter expansion patterns found
- Command exited with code 0 and no error

## Concepts
- MCP server binary inspection
- shell parameter expansion
- environment variable secrets

## Files
- `/opt/homebrew/lib/node_modules/@agentmemory/mcp/bin.mjs`

_Importance: 4 · Confidence: 1_
